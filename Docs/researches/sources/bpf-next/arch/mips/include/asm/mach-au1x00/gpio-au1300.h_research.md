# Research: sources/bpf-next/arch/mips/include/asm/mach-au1x00/gpio-au1300.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-au1x00/gpio-au1300.h`
GPIO helper layer for the Au1300 GPIC-style controller. It provides simple raw MMIO accessors for get/set/direction, IRQ<->GPIO conversion, validity checks gated by `alchemy_get_cputype()`, and a helper to read hardware-latched initial levels for GPIO0-63. Dependencies are `addrspace.h`, `io.h`, and `au1000.h`; integration role is the low-level board/driver interface for the GPIC-backed GPIO block. Risk/study note: it assumes banked 32-bit register layout and only the Au1300 case is accepted.
