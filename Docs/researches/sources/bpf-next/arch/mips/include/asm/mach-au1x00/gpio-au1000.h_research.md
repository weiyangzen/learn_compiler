# Research: sources/bpf-next/arch/mips/include/asm/mach-au1x00/gpio-au1000.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-au1x00/gpio-au1000.h`
GPIO helper layer for Au1000/Au1500/Au1100/Au1550/Au1200 non-GPIC GPIO blocks. It defines GPIO namespaces, register offsets for SYS/GPIO2 blocks, SoC-specific GPIO<->IRQ mapping helpers, GPIO1/GPIO2 direction/value operations, shared-interrupt control for GPIO2, and wrapper functions that dispatch by detected CPU type. Dependencies include `au1000.h`, raw MMIO, IRQ save/restore, and CPU-type detection; integration role is pre-gpiolib and low-level GPIO/IRQ support. Risks/study notes: mappings differ substantially by SoC, GPIO2 shared-interrupt semantics are special-cased, and some functionality relies on prior block enable/input-enable writes.
