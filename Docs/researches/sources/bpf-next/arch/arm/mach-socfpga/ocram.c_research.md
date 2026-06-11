# Research: sources/bpf-next/arch/arm/mach-socfpga/ocram.c

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-socfpga/ocram.c`
OCRAM ECC enablement for legacy and Arria10 SoCFPGA. The Arria10 path is more elaborate: disable ECC/interrupts, initialize memory through the hardware init block with polling, clear pending error bits, then re-enable; study `altr_init_memory_port()` and the small bit-manipulation helpers, with main risk being timeout-driven partial initialization.
