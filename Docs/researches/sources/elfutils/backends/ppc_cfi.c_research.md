# Research: sources/elfutils/backends/ppc_cfi.c

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/ppc_cfi.c`
Purpose: default DWARF CFI for PowerPC/PPC64. Important symbols: `ppc_abi_cfi`, saved `r2`, `r13`, `r14-r31`, LR register 65, data-alignment factor based on ELF class, and PPC64 alias `ppc64_abi_cfi`. Integration role: baseline unwind assumptions for both 32- and 64-bit PowerPC. Risk is that vector non-volatile registers are only noted in comments because their DWARF numbers lie outside supported CFI range.
