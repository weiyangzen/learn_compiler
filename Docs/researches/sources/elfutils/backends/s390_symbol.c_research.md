# Research: sources/elfutils/backends/s390_symbol.c

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/s390_symbol.c`
Purpose: simple relocation typing plus `_GLOBAL_OFFSET_TABLE_` special-case validation for s390. Important symbols: `s390_reloc_simple_type` and `s390_check_special_symbol`, which allows GOT symbols associated with `.got` or `.got.plt` so long as the value falls in `.got`. Integration role: supports relocation application and symbol sanity checks. Risk is linear section search and dependence on the `.got` range rather than the nominal defining section.
