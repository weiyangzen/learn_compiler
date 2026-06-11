# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4a/pinmux-sh7722.c

Source group: `group-000881-0c9b2aeef55a`
Grouped report: `Docs/researches/groups/group-000881-0c9b2aeef55a_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/pinmux-sh7722.c`
Minimal platform pin-function controller registration for SH7722. It contributes one MMIO resource range (`0xa4050100-0xa405018f`) and calls `sh_pfc_register("pfc-sh7722", ...)` at `arch_initcall`. Dependency surface is tiny: `struct resource`, `cpu/pfc.h`, and the generic SH PFC core. Risk is entirely in the fixed resource window; there is no validation or per-pin policy here.
