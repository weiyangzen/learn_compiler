# Research: sources/elfutils/backends/i386_retval.c

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/i386_retval.c`
Purpose: computes DWARF expressions describing Linux/i386 return-value locations from a function type DIE. Important symbols: `loc_intreg`, `loc_fpreg`, `loc_aggregate`, and `i386_return_value_location`; dependencies are libdw/libdwarf helpers from `libebl_CPU.h` like `dwarf_peeled_die_type`, `dwarf_is_pointer`, and `CASE_POINTER`. Integration role: backend hook for pretty-printing/unwinding ABI results; risk is that only basic scalar/aggregate rules are modeled, with unknown-but-well-formed types collapsed to `-2`, so exotic DWARF encodings or large FP returns are intentionally unsupported.
