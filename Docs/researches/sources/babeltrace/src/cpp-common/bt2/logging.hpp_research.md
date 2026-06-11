# Research: sources/babeltrace/src/cpp-common/bt2/logging.hpp

Source group: `group-000013-a9f94ea7801e`
Grouped report: `Docs/researches/groups/group-000013-a9f94ea7801e_research.md`

## `sources/babeltrace/src/cpp-common/bt2/logging.hpp`
- Purpose: C++ enum facade for Babeltrace logging levels.
- Important symbols: `enum class LoggingLevel` mapping directly to `BT_LOGGING_LEVEL_*`; guarded by `BT_DIAG_PUSH/POP` and `BT_DIAG_IGNORE_SHADOW`.
- Dependencies/integration: used by query/component wrappers and bridge code instead of raw C enums.
- Risks/study notes: purely a value-mapping header; ABI relevance is that enum constants intentionally mirror C API numeric values.
