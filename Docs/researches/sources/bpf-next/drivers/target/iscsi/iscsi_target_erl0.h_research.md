# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target_erl0.h

Source group: `group-003354-ca9ac30ef829`
Grouped report: `Docs/researches/groups/group-003354-ca9ac30ef829_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_erl0.h`
- Purpose: exports ERL0/dataout/timer/connection-exit helpers.
- Important symbols: pre/post DataOUT checks, Time2Retain timer handlers, connection reinstatement trigger, ERL0 fallback, exit handling.
- Dependencies: opaque command/connection/session types and `bool`.
- Integration role: consumed by login, receive, and recovery code.
- Risks: prototypes expose concurrency-sensitive operations without documenting required locks, except one lockdep assertion in implementation.
- Study notes: use as a map of the main ERL0 entry points.
