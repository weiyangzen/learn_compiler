# Research: sources/elfutils/libdw/dwarf_default_lower_bound.c

Source group: `group-004709-a20ba873e667`
Grouped report: `Docs/researches/groups/group-004709-a20ba873e667_research.md`

## `sources/elfutils/libdw/dwarf_default_lower_bound.c`
- Purpose: maps language codes to default subrange lower bounds for DWARF5 (`dwarf_default_lower_bound`) and DWARF6 language-name scheme (`dwarf_language_lower_bound`).
- Important symbols: the two public functions and extensive switch tables over `DW_LANG_*` and `DW_LNAME_*`.
- Dependencies: `dwarf.h` language enums, `__libdw_seterrno`.
- Integration role: semantic helper used by array/subrange sizing logic when `DW_AT_lower_bound` is absent.
- Risks: tables must be kept current with evolving language specs; unknown codes are errors, not defaults.
- Study notes: most C-family and modern languages map to `0`, Fortran/Ada/Pascal-like languages to `1`.
