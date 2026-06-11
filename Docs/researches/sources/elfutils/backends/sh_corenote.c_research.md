# Research: sources/elfutils/backends/sh_corenote.c

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/sh_corenote.c`
Purpose: SH Linux core-note register mappings. Important config: `prstatus_regs` covers `r0-r15`, `pc`, `pr`, `sr`, `gbr`, `mach`, `macl`; `PRSTATUS_REGSET_ITEMS` exposes `tra`; `fpregset_regs` maps `fr*`, `xf*`, `fpscr`, and `fpul`. Integration role: uses `linux-core-note.c` to describe SH core dumps. Risk is that offsets for FP registers are expressed as element counts, so this file is layout-sensitive and worth double-checking against kernel definitions.
