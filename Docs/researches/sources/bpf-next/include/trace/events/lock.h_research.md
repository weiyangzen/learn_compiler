# Research: sources/bpf-next/include/trace/events/lock.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/lock.h`
- Purpose: traces lockdep acquisition/release events when enabled, plus generic contention begin/end events always present.
- Important symbols: flag bits `LCB_F_*`, `lock_acquire`, shared `lock` event class for release/contended/acquired, and `contention_begin` / `contention_end`.
- Dependencies/integration: `CONFIG_LOCKDEP` and `CONFIG_LOCK_STAT` gate structured lockdep events; contention events take raw lock pointers and bitflag type hints.
- Risk/study note: contention events expose less semantic detail than lockdep events, so precise lock class/type mapping may require external symbol/context knowledge.
