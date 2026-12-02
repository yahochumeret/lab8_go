# Лабораторная работа №8 — REST API на Go

Простой REST API для работы с пользователями. Данные хранятся в SQLite в файле `users.db`.

## Запуск

1. Установить Go версии 1.22 или новее.
2. Открыть терминал в папке проекта.
3. Выполнить команды:

```bash
go mod tidy
go run .
```

Сервер будет доступен по адресу `http://localhost:8080`.

## Формат пользователя

```json
{
  "id": 1,
  "name": "Ivan",
  "age": 20
}
```

При создании и обновлении передаются `name` и `age`. Поле `id` создаётся автоматически.

## Маршруты API

| Метод | URL | Назначение |
|---|---|---|
| GET | `/users` | Получить список пользователей |
| GET | `/users/{id}` | Получить одного пользователя |
| POST | `/users` | Добавить пользователя |
| PUT | `/users/{id}` | Изменить пользователя |
| DELETE | `/users/{id}` | Удалить пользователя |

### Примеры запросов

Получить список:

```bash
curl http://localhost:8080/users
```

Добавить пользователя:

```bash
curl -X POST http://localhost:8080/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Ivan","age":20}'
```

Получить пользователя с ID 1:

```bash
curl http://localhost:8080/users/1
```

Изменить пользователя:

```bash
curl -X PUT http://localhost:8080/users/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Petr","age":25}'
```

Удалить пользователя:

```bash
curl -X DELETE http://localhost:8080/users/1
```

## Пагинация и фильтрация

Параметры передаются в URL:

- `limit` — сколько записей вернуть (от 1 до 100, по умолчанию 10).
- `offset` — сколько записей пропустить (по умолчанию 0).
- `name` — поиск по части имени.
- `age` — точный поиск по возрасту.

Пример:

```bash
curl "http://localhost:8080/users?name=iv&age=20&limit=5&offset=0"
```

## Проверка ошибок

- `400 Bad Request` — неверный JSON, пустое имя, неправильный возраст или параметры.
- `404 Not Found` — пользователь с таким ID не найден.
- `500 Internal Server Error` — внутренняя ошибка базы данных.

Возраст должен быть от 0 до 120, имя не должно быть пустым.

## Запуск тестов

```bash
go test -v
```

Тесты проверяют создание, получение списка, получение одного пользователя, обновление, удаление, валидацию и ответ для отсутствующего пользователя.

## Как устроена программа

- `main.go` — запуск сервера и подключение базы данных.
- `database.go` — создание таблицы `users`.
- `users.go` — маршруты, SQL-запросы, проверка данных и JSON-ответы.
- `users_test.go` — автоматические тесты.







1. Добавить пользователя
Invoke-RestMethod -Method POST -Uri "http://localhost:8080/users" -ContentType "application/json" -Body '{"name":"Ivan","age":20}'


2. Добавить второго пользователя
Invoke-RestMethod -Method POST -Uri "http://localhost:8080/users" -ContentType "application/json" -Body '{"name":"Anna","age":18}'


3. Получить всех пользователей
Invoke-RestMethod -Uri "http://localhost:8080/users"


4. Найти пользователя по имени
Invoke-RestMethod -Uri "http://localhost:8080/users?name=Ann"


5. Проверить пагинацию
Invoke-RestMethod -Uri "http://localhost:8080/users?limit=1&offset=0"


6. Проверить обновление
Invoke-RestMethod -Method PUT -Uri "http://localhost:8080/users/1" -ContentType "application/json" -Body '{"name":"Petr","age":25}'


7. Проверить удаление
Invoke-RestMethod -Method DELETE -Uri "http://localhost:8080/users/1"

go test -v