# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4a/pinmux-sh7785.c

Source group: `group-000881-0c9b2aeef55a`
Grouped report: `Docs/researches/groups/group-000881-0c9b2aeef55a_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/pinmux-sh7785.c`
Single-range pinmux registration for SH7785 using `sh_pfc_register("pfc-sh7785", ...)`. The file’s only configuration is the MMIO window `0xffe70000-0xffe7008f`. Risk is low in code complexity and high in data correctness: any address mismatch breaks all pinctrl integration.
