# Research: sources/bpf-next/arch/arm/mach-lpc32xx/common.h

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-lpc32xx/common.h`
- Header declaring shared LPC32xx init hooks, UID accessor, and suspend-code size symbols.
- Study note: `lpc32xx_sys_suspend` / `_sz` are the C-to-assembly linkage between PM C code and `suspend.S`.
