# Research: sources/bpf-next/arch/x86/include/asm/kgdb.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/kgdb.h`
Defines the x86 KGDB register numbering/packet sizes and exposes breakpoint and low-level trap APIs. It is the architectural glue between GDB remote protocol expectations and `pt_regs`; key study point is that GDB register order intentionally differs from Linux’s internal register layout.
