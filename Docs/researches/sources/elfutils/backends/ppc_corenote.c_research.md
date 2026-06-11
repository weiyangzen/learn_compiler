# Research: sources/elfutils/backends/ppc_corenote.c

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/ppc_corenote.c`
Purpose: shared PowerPC/PPC64 Linux core-note mapping template. Important config: `BITS`-dependent `prstatus_regs`, FP/Altivec/SPE/TM extra note mappings, type/alignment macros, and named PRSTATUS extras (`nip`, `orig_gpr3`). Integration role: included directly by `ppc64_corenote.c` and used for PPC32 as-is; risk is complexity from many optional note types and unofficial register numbers like `vscr` 67.
