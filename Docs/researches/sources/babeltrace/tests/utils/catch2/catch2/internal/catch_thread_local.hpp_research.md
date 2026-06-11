# Research: sources/babeltrace/tests/utils/catch2/catch2/internal/catch_thread_local.hpp

Source group: `group-000045-fc90a0a45e98`
Grouped report: `Docs/researches/groups/group-000045-fc90a0a45e98_research.md`

## `sources/babeltrace/tests/utils/catch2/catch2/internal/catch_thread_local.hpp`
Purpose: config-gated thread-local storage macro. Important symbols: `CATCH_INTERNAL_THREAD_LOCAL`. Dependencies: `catch_user_config.hpp`. Integration: lets the rest of Catch2 opt into TLS only when thread-safe assertions are enabled. Risks/study notes: empty expansion in default mode means code using it must also be valid as plain storage.
