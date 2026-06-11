# Research: sources/binutils-gdb/gdb/mi/mi-common.c

Source group: `group-000329-ae5bd5ed3884`
Grouped report: `Docs/researches/groups/group-000329-ae5bd5ed3884_research.md`

## `sources/binutils-gdb/gdb/mi/mi-common.c`
- Purpose: string mapping for MI async stop/resume reason enums.
- Important symbols/config: `async_reason_string_lookup[]`, `async_reason_lookup`.
- Dependencies: corresponding enum from `mi-common.h`.
- Integration role: canonical translation from internal `async_reply_reason` values to MI protocol strings.
- Risks: table order must exactly match enum order; `static_assert` guards this.
- Study notes: tiny but protocol-relevant; changes here affect emitted MI async records.
