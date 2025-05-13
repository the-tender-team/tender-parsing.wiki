# Предназначение веток
- `frontend/develop` — аналогична обычному develop, но только для frontend;
- `frontend/design` — разработка дизайна;
- `frontend/sample` — пробная версия сайта на основе шаблона;
- `frontend/test` — тестирование всякого.


# Запросы
Все запросы и ответы со стороны `frontend`'а и `backend`'а должны быть в формате JSON, в том числе в случае ошибки:
```json
{
  "error": "текст ошибки"
}
```


## 1. Авторизация
- **Запрос `frontend`'а:**
```tsx
fetch('/api/user', {
  method: 'GET',
  credentials: 'include',
})
```

- **Ответ `backend`'а в случае успеха:**
```json
{
  "email": "user@example.com",
  "role": "user",
  "regDate": "2024-01-01",
  "userId": "abc123"
}
```

- **Ответ `backend`'а в случае ошибки:**
```json
{
  "error": "not authorized"
}
```