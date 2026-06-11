# Research: sources/babeltrace/include/babeltrace2/error-reporting.h

Source group: `group-000001-6cdc80a75dca`
Grouped report: `Docs/researches/groups/group-000001-6cdc80a75dca_research.md`

## `sources/babeltrace/include/babeltrace2/error-reporting.h`
Purpose: rich thread-local error construction, transfer, inspection, and actor-specific context reporting for the modern API. Important symbols: thread error ownership functions (`bt_current_thread_take_error`, `move_error`, `clear_error`), append-cause status/type enums, actor-specific appenders and convenience macros, error inspection functions, actor-type enum, and accessor families for common/component/message-iterator/component-class cause metadata. Dependencies: `types.h`, `graph/component-class.h`, `stdarg.h`, and internal macros from `babeltrace.h`/`func-status.h`. Integration role: this is the structured error propagation layer for component methods, iterators, query operations, and library callers. Risks/study notes: ownership is unique for `bt_error` but borrowed for causes; correct take/move/release usage is crucial to avoid leaks or losing error context.
