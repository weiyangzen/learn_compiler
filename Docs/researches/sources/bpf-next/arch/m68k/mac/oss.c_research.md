# Research: sources/bpf-next/arch/m68k/mac/oss.c

Source group: `group-000763-70319ecea3ef`
Grouped report: `Docs/researches/groups/group-000763-70319ecea3ef_research.md`

## `sources/bpf-next/arch/m68k/mac/oss.c`
Supports the IIfx OSS chip, which replaces VIA2 and provides programmable interrupt levels. `oss_init()` detects `MAC_MODEL_IIFX` and clears all source levels, `oss_register_interrupts()` installs chained handlers for ADB/SCSI/NuBus/SCC/VIA1, and `oss_irq_enable/disable()` map mach-specific IRQs to OSS sources. Integration role is alternate interrupt-controller backend; risk is limited visibility into pending/ack behavior, noted directly in comments.
