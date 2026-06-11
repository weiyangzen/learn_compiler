# Research: sources/bpf-next/arch/nios2/include/asm/swab.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/include/asm/swab.h`
Purpose: optional byte-swap acceleration using a Nios II custom instruction. Important config gates are `CONFIG_NIOS2_CI_SWAB_SUPPORT`, `__GNUC__`, and `CONFIG_NIOS2_CI_SWAB_NO`; exported helpers are `__arch_swab16`/`__arch_swab32`. Integration role: overrides generic swab when hardware support exists; risk: tied to toolchain builtin support and correct custom-instruction number.
