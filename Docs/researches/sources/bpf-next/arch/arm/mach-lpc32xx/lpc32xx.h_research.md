# Research: sources/bpf-next/arch/arm/mach-lpc32xx/lpc32xx.h

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-lpc32xx/lpc32xx.h`
- Large platform header with physical base addresses, MMIO translation macros, and a wide register/bitfield catalog for clock/power, interrupt, timer, UART, GPIO, and USB blocks.
- Integration role: this is the central hardware ABI layer for all visible LPC32xx C and assembly files. Risk: many macros embed `io_p2v()` directly, so they assume the fixed early mapping layout.
