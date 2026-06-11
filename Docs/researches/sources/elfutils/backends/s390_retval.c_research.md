# Research: sources/elfutils/backends/s390_retval.c

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/s390_retval.c`
Purpose: computes S/390 return-value locations. Important symbols: `loc_intreg` (`r2/r3`), `loc_fpreg` (`f0`), `loc_aggregate` hidden-pointer in `r2`, and `s390_return_value_location`; dependencies include CU address-size lookup via `dwarf_diecu`. Integration role: chooses between FP, integer, or aggregate return rules with pointer width coming from CU address size. Risk is mix of `dwarf_attr` and `dwarf_attr_integrate` usage, which may matter when studying split DWARF/inlined attribute behavior.
