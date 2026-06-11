# Research: sources/babeltrace/src/logging/log.h

Source group: `group-000026-e62fa3f5f22e`
Grouped report: `Docs/researches/groups/group-000026-e62fa3f5f22e_research.md`

## `sources/babeltrace/src/logging/log.h`
Builds the convenience logging macro family (`BT_LOGT/D/I/W/E/F...`) on top of `log-api.h`, using per-translation-unit `BT_LOG_OUTPUT_LEVEL` and optional `BT_LOG_TAG`. It completely compiles out disabled levels through `BT_LOG_ENABLED_*` branches and falls back to `_BT_LOG_UNUSED()` so call-site arguments still type-check. Study note: runtime cost is intentionally kept low, but `BT_LOG_OUTPUT_LEVEL` should remain a simple expression because it is evaluated at every enabled call site.
