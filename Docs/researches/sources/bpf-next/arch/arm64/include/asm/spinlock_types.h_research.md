# Research: sources/bpf-next/arch/arm64/include/asm/spinlock_types.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/spinlock_types.h`
Purpose: type-only include wrapper for qspinlock/qrwlock raw types. It errors on direct inclusion outside the expected include chain. Integration: protects include hygiene more than runtime behavior.
