# Лабораторна робота 2. Створення складних SQL запитів

## Загальна інформація

**Здобувач освіти:** Циплюк Дмитро

**Група:** ІПЗ-31  

**Обраний рівень складності:** 2

## Виконання завдань

### Рівень 1

#### 1. З’єднання таблиць

**Завдання 1.1:** INNER JOIN - товари з категоріями та постачальниками

```sql
SELECT
    p.product_name,
    c.category_name,
    s.company_name,
    p.unit_price
FROM products p
INNER JOIN categories c ON p.category_id = c.category_id
INNER JOIN suppliers s ON p.supplier_id = s.supplier_id
ORDER BY c.category_name, p.product_name;
```

**Результат виконання:**
<img width="1537" height="818" alt="image" src="https://github.com/user-attachments/assets/c5409256-ff68-4942-9654-4f90f7e065fa" />




**Пояснення:** Запит з’єднує таблиці products, categories і suppliers. INNER JOIN залишає лише товари, для яких знайдено і категорію, і постачальника.



**Завдання 1.2:** LEFT JOIN - клієнти з кількістю замовлень

```sql
SELECT
    c.contact_name,
    c.customer_type,
    r.region_name,
    COUNT(o.order_id) AS order_count
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
LEFT JOIN regions r ON c.region_id = r.region_id
GROUP BY c.customer_id, c.contact_name, c.customer_type, r.region_name
ORDER BY order_count DESC;
```

**Результат виконання:**

<img width="1520" height="722" alt="image" src="https://github.com/user-attachments/assets/b661a732-98c6-4229-9510-0537634ed929" />


**Пояснення:** LEFT JOIN зберігає всіх клієнтів, навіть без замовлень (для них було б 0), а INNER JOIN їх відкинув би. У цій базі замовлення є в кожного клієнта.



**Завдання 1.3:** Множинне з’єднання - детальна інформація про замовлення

```sql
SELECT
    o.order_id,
    o.order_date,
    c.contact_name,
    e.first_name || ' ' || e.last_name AS employee,
    p.product_name,
    cat.category_name,
    oi.quantity,
    oi.unit_price
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
JOIN employees e ON o.employee_id = e.employee_id
JOIN order_items oi ON o.order_id = oi.order_id
JOIN products p ON oi.product_id = p.product_id
JOIN categories cat ON p.category_id = cat.category_id
ORDER BY o.order_id;
```

**Результат виконання:**

<img width="1532" height="793" alt="image" src="https://github.com/user-attachments/assets/96b199cb-2243-4b25-9f62-581f671ddda7" />


**Пояснення:** З’єднано 6 таблиць: замовлення, клієнт, співробітник, позиції, товар, категорія. Кожен рядок результату - одна позиція замовлення.


#### 2. Агрегатні функції

**Завдання 2.1:** Статистика товарів за категоріями

```sql
SELECT
    c.category_name,
    COUNT(p.product_id) AS product_count,
    AVG(p.unit_price) AS avg_price,
    MIN(p.unit_price) AS min_price,
    MAX(p.unit_price) AS max_price
FROM categories c
LEFT JOIN products p ON c.category_id = p.category_id
GROUP BY c.category_id, c.category_name
ORDER BY product_count DESC;
```

**Результат виконання:**

<img width="1562" height="671" alt="image" src="https://github.com/user-attachments/assets/63900327-71e6-44f7-9876-2398ebd628d5" />


**Пояснення:** COUNT, AVG, MIN і MAX рахуються для кожної категорії. Для категорій без товарів кількість 0, а ціни NULL.



**Завдання 2.2:** Продажі за регіонами з використанням HAVING

```sql
SELECT
    r.region_name,
    SUM(oi.quantity * oi.unit_price * (1 - oi.discount)) AS total_sales
FROM regions r
JOIN customers c ON r.region_id = c.region_id
JOIN orders o ON c.customer_id = o.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
GROUP BY r.region_name
HAVING SUM(oi.quantity * oi.unit_price) > 0
ORDER BY total_sales DESC;
```

**Результат виконання:**

<img width="1483" height="698" alt="image" src="https://github.com/user-attachments/assets/23e37761-52d6-4a1b-8a4e-d62405793ec0" />


**Пояснення:** SUM рахує продажі з урахуванням знижки за замовленнями всіх статусів. HAVING фільтрує вже згруповані регіони.



**Завдання 2.3:** Постачальники з кількістю товарів більше 2

```sql
SELECT
    s.company_name,
    COUNT(p.product_id) AS product_count
FROM suppliers s
JOIN products p ON s.supplier_id = p.supplier_id
GROUP BY s.supplier_id, s.company_name
HAVING COUNT(p.product_id) > 2;
```

**Результат виконання:**

<img width="1158" height="725" alt="image" src="https://github.com/user-attachments/assets/c05241a5-655b-41bb-96ef-ec1e815d3045" />


**Пояснення:** Товари групуються за постачальниками, HAVING залишає тих, у кого їх більше двох.



#### 3. Базові підзапити

**Завдання 3.1:** Товари з ціною вище середньої по категорії

```sql
SELECT
    p.product_name,
    p.unit_price,
    c.category_name
FROM products p
JOIN categories c ON p.category_id = c.category_id
WHERE p.unit_price > (
    SELECT AVG(p2.unit_price)
    FROM products p2
    WHERE p2.category_id = p.category_id
)
ORDER BY c.category_name, p.unit_price DESC;
```

**Результат виконання:**

<img width="1527" height="808" alt="image" src="https://github.com/user-attachments/assets/3b125503-9b5b-420c-a298-44b7752b2cb8" />


**Пояснення:** Корельований підзапит обчислює середню ціну категорії поточного товару.



**Завдання 3.2:** Клієнти із замовленнями у 2024 році (IN)

```sql
SELECT
    customer_id,
    contact_name,
    customer_type
FROM customers
WHERE customer_id IN (
    SELECT customer_id
    FROM orders
    WHERE order_date >= '2024-01-01'
      AND order_date < '2025-01-01'
);
```

**Результат виконання:**

<img width="1530" height="757" alt="image" src="https://github.com/user-attachments/assets/04ba7db4-b69a-4ab6-a54f-799f2d1a68c2" />


**Пояснення:** Підзапит повертає ідентифікатори клієнтів із замовленнями за 2024 рік, IN відбирає цих клієнтів.



**Завдання 3.3:** Товари з загальною кількістю продажів (підзапит у SELECT)

```sql
SELECT
    p.product_name,
    p.unit_price,
    (
        SELECT COALESCE(SUM(oi.quantity), 0)
        FROM order_items oi
        WHERE oi.product_id = p.product_id
    ) AS total_sold
FROM products p
ORDER BY total_sold DESC;
```


<img width="972" height="802" alt="image" src="https://github.com/user-attachments/assets/f6616508-933f-4a38-85f4-792a27a10786" />


**Пояснення:** Для кожного товару підсумовується кількість у замовленнях; COALESCE замінює NULL на 0.



**Завдання 3.4:** Клієнти хоча б з одним замовленням (EXISTS)

```sql
SELECT
    c.customer_id,
    c.contact_name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);
```


<img width="792" height="697" alt="image" src="https://github.com/user-attachments/assets/319c54fb-7bb3-4407-9865-379b06dd205b" />


**Пояснення:** EXISTS перевіряє, чи є хоча б одне замовлення клієнта.



### Рівень 2

#### 4. Складні з’єднання

**Завдання 4.1:** RIGHT JOIN - аналіз категорій та товарів

```sql
SELECT
    c.category_name,
    COUNT(p.product_id) AS products_count,
    COALESCE(AVG(p.unit_price), 0) AS avg_price
FROM products p
RIGHT JOIN categories c ON p.category_id = c.category_id
GROUP BY c.category_id, c.category_name
ORDER BY products_count DESC;
```


<img width="703" height="715" alt="image" src="https://github.com/user-attachments/assets/f0ddfdf1-2687-4bd5-a5b8-dff930ccf954" />


**Пояснення:** RIGHT JOIN зберігає всі категорії, навіть порожні.


**Завдання 4.2:** Self-join - співробітники та керівники

```sql
SELECT
    e1.first_name || ' ' || e1.last_name AS employee,
    e1.title AS employee_title,
    e2.first_name || ' ' || e2.last_name AS manager,
    e2.title AS manager_title
FROM employees e1
LEFT JOIN employees e2
    ON e1.reports_to = e2.employee_id
ORDER BY e2.last_name, e1.last_name;
```


<img width="845" height="781" alt="image" src="https://github.com/user-attachments/assets/3d43a673-f512-41b2-8c8c-8d98294d35f8" />


**Пояснення:** Таблиця employees з’єднується сама з собою. У генерального директора керівника немає (NULL).


**Завдання 4.3:** FULL OUTER JOIN - усі категорії та товари

```sql
SELECT
    c.category_name,
    p.product_name,
    p.unit_price
FROM categories c
FULL OUTER JOIN products p
    ON c.category_id = p.category_id
ORDER BY c.category_name;
```

<img width="748" height="825" alt="image" src="https://github.com/user-attachments/assets/68aefd8c-5d51-480a-bc2e-30f2977a4e14" />


**Пояснення:** Показує всі записи з обох таблиць: і порожні категорії, і товари без категорії, якщо такі є.


**Завдання 4.4:** Умовне з’єднання - товари дорожчі за 1000 грн

```sql
SELECT
    c.category_name,
    p.product_name,
    p.unit_price
FROM categories c
LEFT JOIN products p
    ON c.category_id = p.category_id
    AND p.unit_price > 1000
ORDER BY c.category_name;
```

**Результат виконання:**

<img width="652" height="738" alt="image" src="https://github.com/user-attachments/assets/7d82a17b-e00d-40e3-88a9-f7ea0a6f14c5" />

**Пояснення:** Умова ціни стоїть в ON, тому категорії без відповідних товарів залишаються в результаті з NULL. У WHERE ця умова їх відкинула б.



#### 5. Віконні функції

**Завдання 5.1:** Ранжування товарів за ціною в категоріях

```sql
SELECT
    p.product_name,
    c.category_name,
    p.unit_price,
    ROW_NUMBER() OVER (
        PARTITION BY c.category_id
        ORDER BY p.unit_price DESC
    ) AS row_num,
    RANK() OVER (
        PARTITION BY c.category_id
        ORDER BY p.unit_price DESC
    ) AS price_rank,
    DENSE_RANK() OVER (
        PARTITION BY c.category_id
        ORDER BY p.unit_price DESC
    ) AS dense_rank
FROM products p
JOIN categories c ON p.category_id = c.category_id
ORDER BY c.category_name, p.unit_price DESC;
```

**Результат виконання:**

<img width="963" height="692" alt="image" src="https://github.com/user-attachments/assets/ef7077d8-235c-4f7c-9996-732fa5206fbd" />


**Пояснення:** ROW_NUMBER дає унікальні номери, RANK пропускає номери після однакових цін, DENSE_RANK не пропускає.



**Завдання 5.2:** LAG і LEAD - порівняння замовлень

```sql
SELECT
    order_id,
    customer_id,
    order_date,
    freight,
    LAG(freight) OVER (
        PARTITION BY customer_id
        ORDER BY order_date
    ) AS previous_freight,
    LEAD(freight) OVER (
        PARTITION BY customer_id
        ORDER BY order_date
    ) AS next_freight
FROM orders
ORDER BY customer_id, order_date;
```

<img width="977" height="712" alt="image" src="https://github.com/user-attachments/assets/85b78976-44a0-4a2f-abc4-96faff61c40e" />


**Пояснення:** Для кожного замовлення показано вартість доставки попереднього та наступного замовлення того ж клієнта. Якщо такого немає, значення NULL.



**Завдання 5.3:** PARTITION BY - середня ціна товарів у категоріях

```sql
SELECT
    product_name,
    category_id,
    unit_price,
    AVG(unit_price) OVER (
        PARTITION BY category_id
    ) AS category_avg_price
FROM products
ORDER BY category_id, unit_price DESC;
```

<img width="961" height="700" alt="image" src="https://github.com/user-attachments/assets/0d866ffa-1a65-4490-8149-5eed347ad26a" />


**Пояснення:** На відміну від GROUP BY, віконна функція зберігає всі товари й додає до кожного середню ціну його категорії.


## Висновки

Під час роботи в Supabase виконано запити з різними типами з’єднань (INNER, LEFT, RIGHT, FULL OUTER, self-join, умовне), агрегатні функції з GROUP BY і HAVING, підзапити з IN та EXISTS, а також віконні функції ROW_NUMBER, RANK, DENSE_RANK, LAG, LEAD і PARTITION BY.

**Самооцінка:** 4

**Обґрунтування:** виконано завдання рівнів 1 та 2.
