# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4a/pinmux-sh7724.c

Source group: `group-000881-0c9b2aeef55a`
Grouped report: `Docs/researches/groups/group-000881-0c9b2aeef55a_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/pinmux-sh7724.c`
Registers the SH7724 PFC block as `pfc-sh7724` with a single MMIO resource `0xa4050100-0xa405016f`. Integration is through `sh_pfc_register()` in `plat_pinmux_setup()`, scheduled with `arch_initcall`. This file is pure board-description code; the only practical study point is confirming the resource range against the SoC PFC driver.
