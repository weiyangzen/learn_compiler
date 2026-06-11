# Research: sources/bpf-next/arch/sparc/lib/fls64.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/fls64.S`
Default `__fls` for 64-bit values. It repeatedly checks high halves/quarters/bytes/nibbles/bits by shifting the operand left and decrementing a position counter from 63 or 31 depending on whether the top 32 bits were nonzero. Integration is the boot-time-patchable baseline for 64-bit highest-set-bit search.
