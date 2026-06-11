# Research: sources/bpf-next/arch/arm/lib/strrchr.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/strrchr.S`
Byte-by-byte `strrchr` implementation that tracks the last seen match in `r3` while scanning to the terminating NUL. It returns the last match pointer or `NULL`.
