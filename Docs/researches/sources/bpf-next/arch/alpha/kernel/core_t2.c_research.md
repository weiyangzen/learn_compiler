# Research: sources/bpf-next/arch/alpha/kernel/core_t2.c

Source group: `group-000677-60ec0ffad3b1`
Grouped report: `Docs/researches/groups/group-000677-60ec0ffad3b1_research.md`

## `sources/bpf-next/arch/alpha/kernel/core_t2.c`
- Purpose: handles T2 config-space access, DMA window programming, save/restore of console DMA/HAE state, and special multi-CPU machine-check handling.
- Dependencies/integration/risk/study notes: depends on T2 HAE registers, `iommu_arena_new`, Alpha mcheck globals, and precise barriers/delays. The standout risk is the “broadcast” machine-check model: the code tracks per-CPU and global expectation state and waits with `udelay(100)` to sort real faults from spurious follow-on checks.
