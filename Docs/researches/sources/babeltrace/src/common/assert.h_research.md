# Research: sources/babeltrace/src/common/assert.h

Source group: `group-000011-149f36b0923d`
Grouped report: `Docs/researches/groups/group-000011-149f36b0923d_research.md`

## `sources/babeltrace/src/common/assert.h`
- Purpose: defines Babeltrace-owned assertion macros instead of libc `assert()`, with an always-on path (`BT_ASSERT`) and a debug-only path (`BT_ASSERT_DBG`).
- Important symbols/configuration: `bt_common_assert_failed()` is the noreturn failure hook; `BT_ASSERT()` stringifies the condition with `G_STRINGIFY`; `BT_ASSERT_DBG()` compiles to `BT_USE_EXPR(_cond)` unless `BT_DEBUG_MODE` or `BT_DOXY` is set; `BT_ASSERT_DBG_FUNC` marks helper functions as debug-only.
- Dependencies/integration: depends on GLib and `common/macros.h`; all failure paths ultimately route to `bt_common_abort()` via the implementation of `bt_common_assert_failed()` elsewhere.
- Risks/study notes: `BT_ASSERT_DBG()` suppresses evaluation side effects in non-debug builds, so callers must not rely on assertion expressions doing work.
