# Research: sources/bpf-next/arch/sparc/lib/locks.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/locks.S`
Visible portion of low-level SMP read/write lock helpers: `___rw_read_enter`, `___rw_read_exit`, `___rw_read_try`, and `___rw_write_enter`, plus spin-on-write-lock loops. The implementation uses a lock byte at `[%g1 + 3]`, manipulates a counter word at `[%g1]`, and preserves `%o7` through `%g4`; comments explicitly optimize for fast-path cleverness. Risks are subtle state encoding in the shared word/byte and the fact that only part of the rwlock API is shown in this prompt.
