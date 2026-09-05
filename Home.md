# Проект по дисциплине «Технологии и методы программирования»

Учебная группа: 251-354
Репозиторий: vlotter/TIMP-2026(https://github.com/ваше_имя_пользователя/timp26](https://github.com/vlotter/TIMP-2026)

---

## Состав команды

| Участник | Роль | Задачи |
|:---|:---|:---|
| Белобородько Владислав Иванович | Team Lead / Backend | Архитектура, TCP-сервер, БД SQLite, интеграция алгоритмов |
| Пономарев Иван Алексеевич | Frontend Developer | Qt GUI клиент, UI/UX, взаимодействие с сервером |
| Рубцов Давид | DevOps / Support | Docker, docker-compose, инфраструктура, сборка CMake |

---

## Вариант задания (Вариант 3)

| Алгоритм | Реализация |
|:---|:---|
| Шифр Виженера | Симметричное шифрование/дешифрование |
| SHA-512 | Хеширование (кастомная реализация customsha512) |
| Метод деления пополам | Численное решение нелинейных уравнений f(x) = x^2 - target |
| Графы | Поиск кратчайшего расстояния между вершинами графа |

---

## Структура проекта

timp26/
├── Server/        — Qt TCP-сервер (включает customsha512, работу с БД)
├── Client/        — Qt Widgets GUI клиент (интерфейс пользователя)
├── UnitTests/     — Модульные тесты компонентов
├── DataBase/      — Демо работы с базой данных (SQLite)
├── Singleton/     — Примеры реализации паттерна Singleton (classic, safe)
├── Docs/          — Документация (Requirements, TestCases) и UML (PlantUML)
├── Dockerfile     — Конфигурация сборки Docker-образа
└── docker-compose.yml — Конфигурация для запуска контейнеров

---

## UML Диаграммы

### Use Case (Диаграмма вариантов использования)
![Use Case Diagram](https://github.com/vlotter/TIMP-2026/blob/main/Docs/UseCase.png)

### Class Diagram (Диаграмма классов)
![Class Diagram](https://github.com/vlotter/TIMP-2026/blob/main/Docs/Classes.png)

---