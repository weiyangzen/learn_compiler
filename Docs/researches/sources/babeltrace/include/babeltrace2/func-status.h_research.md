# Research: sources/babeltrace/include/babeltrace2/func-status.h

Source group: `group-000001-6cdc80a75dca`
Grouped report: `Docs/researches/groups/group-000001-6cdc80a75dca_research.md`

## `sources/babeltrace/include/babeltrace2/func-status.h`
Purpose: internal numeric status-code macro definitions shared across typed public enums. Important symbols: `__BT_FUNC_STATUS_*` values for OK, END, AGAIN, NOT_FOUND, UNKNOWN_OBJECT, INTERRUPTED, and several error classes. Dependencies: requires inclusion via `babeltrace.h`; intentionally has no include guards so values can be reused across headers. Integration role: centralizes numeric ABI for many public status enums without exposing those raw macro names as API. Risks/study notes: comments explicitly say these macros are not for user code; type safety depends on wrapping them in typed enums elsewhere.
