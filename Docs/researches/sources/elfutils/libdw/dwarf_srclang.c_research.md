# Research: sources/elfutils/libdw/dwarf_srclang.c

Source group: `group-004711-3097eadec8ef`
Grouped report: `Docs/researches/groups/group-004711-3097eadec8ef_research.md`

## `sources/elfutils/libdw/dwarf_srclang.c`
Purpose: bridge old `DW_LANG_*` encodings and newer `DW_LNAME_*` plus version pairs, and expose public language queries. Important symbols: `srclang_to_language`, `language_to_srclang`, versioned `dwarf_srclang`, and `dwarf_language`; mappings include recent language constants and compatibility quirks like assembly and C++03 handling. Dependencies/integration: uses `dwarf_attr_integrate`/`dwarf_formudata`; symbol-version macros tie behavior to ABI in `libdw.map`. Risks/study notes: mapping tables are policy-heavy and easy to regress as DWARF evolves; notable oddity is `DW_LANG_C_plus_plus_17`/`20` mapping to `DW_LANG_*` instead of `DW_LNAME_*`, which deserves scrutiny during review.
