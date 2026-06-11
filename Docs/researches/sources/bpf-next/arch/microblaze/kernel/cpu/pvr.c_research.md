# Research: sources/bpf-next/arch/microblaze/kernel/cpu/pvr.c

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/cpu/pvr.c`
Low-level PVR access: `get_single_pvr` uses hardcoded `mfs rpvrN` assembly, `cpu_has_pvr()` inspects MSR/PVR bits, and `get_pvr()` reads all 12 slots. This is the hardware-introspection root for `cpuinfo-pvr-full.c` and KGDB; main risks are assembler-encoding assumptions and the confusing documented return-value semantics around simple/full PVR support.
