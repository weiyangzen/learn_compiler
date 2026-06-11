# Research: sources/bpf-next/include/linux/call_once.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/call_once.h`
Purpose: one-time initialization primitive with retry-on-error semantics. Important symbols are `struct once`, states `ONCE_*`, `once_init()`, and `call_once()`, which uses an atomic fast path plus mutex-guarded callback execution. Dependencies are atomics, mutexes, and lockdep naming helpers; integration role is lightweight per-object lazy init. Risk/study note: completion is only recorded for non-negative callback returns, so negative failures reset state and allow repeated attempts.
