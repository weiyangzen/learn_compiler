# Research: sources/bpf-next/arch/arm/lib/changebit.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/changebit.S`
Instantiates `_change_bit` from `bitops.h` using `eor`. Its only role is wiring the shared macro template into a concrete exported assembly implementation.
