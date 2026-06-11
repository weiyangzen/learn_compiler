# Research: sources/babeltrace/include/babeltrace2/babeltrace.h

Source group: `group-000001-6cdc80a75dca`
Grouped report: `Docs/researches/groups/group-000001-6cdc80a75dca_research.md`

## `sources/babeltrace/include/babeltrace2/babeltrace.h`
Purpose: umbrella public header for the modern Babeltrace 2 API. Important symbols/configuration: internal include guards via `__BT_IN_BABELTRACE_H`, C/C++ upcast macros, printf-format attribute selection, `__BT_NOEXCEPT`, inclusion of most graph/plugin/trace/value/logging APIs, and cleanup `#undef`s for internal macros afterward. Dependencies: effectively the entire installed public API surface listed here. Integration role: canonical include entry point; several subordinate headers require inclusion through this file only. Risks/study notes: macro hygiene is carefully managed, so including subordinate private-marked headers directly is intentionally blocked.
