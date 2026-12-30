# Правила репозитория `upassist-cloud/sdks`

Официальный генератор клиентских SDK, публичных OpenAPI-спецификаций и пайплайнов сборки для платформы Upassist.

## Связи

- **Источник OpenAPI:** `upassist-cloud/api` (публичный API).
- **Генерируемые репозитории:** `upassist-js`, `upassist-go`, `upassist-python`.
- **Пайплайн генерации:** `.github/workflows/generate.yml`.

## Обязательные правила

1. Изменения публичного SDK-контракта вносить здесь (в спецификациях, фасадах и генераторе), а не ручными правками в сгенерированных файлах целевых SDK-репо.
2. После обновления `openapi/` проверять генерацию для всех поддерживаемых языков.
3. Не пушить напрямую в `main` без PR и проверки `gitleaks`.

## Скиллы и хуки

- `.agents/skills/upassist-git-pr/SKILL.md`, `upassist-review-checklist`.
- `.claude/hooks/pre-tool-guard.sh`.
- Общая архитектура: [`upassist-cloud/.github`](https://github.com/upassist-cloud/.github).
