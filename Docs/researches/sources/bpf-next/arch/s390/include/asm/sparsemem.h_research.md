# Research: sources/bpf-next/arch/s390/include/asm/sparsemem.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/sparsemem.h`
Provides s390 sparsemem constants (`SECTION_SIZE_BITS`, `MAX_PHYSMEM_BITS`) and CONFIG_NUMA stubs for node selection. The visible NUMA helpers currently always return `0`, so this file is either a placeholder or intentionally architecture-flat at this layer.
