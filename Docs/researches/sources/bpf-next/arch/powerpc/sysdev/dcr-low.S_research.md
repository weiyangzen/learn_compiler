# Research: sources/bpf-next/arch/powerpc/sysdev/dcr-low.S

Source group: `group-000852-435eea665e64`
Grouped report: `Docs/researches/groups/group-000852-435eea665e64_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/dcr-low.S`
Generates indirect DCR read/write entry tables for 1024 DCR numbers and exports `__mfdcr`/`__mtdcr`. It is compact but very hardware-specific assembly; out-of-range access intentionally traps and emits a BUG entry.
