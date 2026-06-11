# Research: sources/bpf-next/arch/arm/mach-sa1100/include/mach/mtd-xip.h

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-sa1100/include/mach/mtd-xip.h`
SA1100 XIP helper macros for MTD, exposing interrupt-pending and timebase sampling via `ICIP`, `ICMR`, and `OSCR`. It depends on `hardware.h` and relaxed MMIO reads; the notable risk is the crude `/4` counter-to-usec approximation, which is documented as crystal-specific.
