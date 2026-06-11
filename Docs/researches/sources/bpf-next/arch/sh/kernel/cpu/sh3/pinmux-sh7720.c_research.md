# Research: sources/bpf-next/arch/sh/kernel/cpu/sh3/pinmux-sh7720.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/pinmux-sh7720.c`
- Minimal SH7720 PFC registration stub. It declares one MMIO resource range and registers `"pfc-sh7720"` in `arch_initcall(plat_pinmux_setup)`.
- Depends on `sh_pfc_register()` from `cpu/pfc.h`. Low complexity, but it is the enabling point for all SH7720 GPIO/pinmux consumers.
