# Research: sources/bpf-next/arch/riscv/include/asm/crash_reserve.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/crash_reserve.h`
Sets crashkernel reservation alignment and low/high address limits using `PMD_SIZE`, `dma32_phys_limit`, and `memblock_end_of_DRAM()`. It is purely kdump reservation policy glue.
