# Research: sources/elfutils/backends/mips_retval.c

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/mips_retval.c`
Purpose: computes MIPS return-value locations, adjusting for O32 vs 64-bit register size. Important symbols: `loc_intreg_o32`, `loc_intreg`, `loc_fpreg_o32`, `loc_fpreg`, `loc_aggregate`, `ARCH_LOC`, and `mips_return_value_location`; dependencies include direct access to `functypedie->cu->dbg->elf` and `gelf_getclass`. Integration role: chooses integer vs FP return registers and aggregate hidden-pointer returns; risks are manual typedef peeling instead of `dwarf_peeled_die_type`, dependence on internal libdw structs (`libdwP.h`), and limited handling for large FP returns.
