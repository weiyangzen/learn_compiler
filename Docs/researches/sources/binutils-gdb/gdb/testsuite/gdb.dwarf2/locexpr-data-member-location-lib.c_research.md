# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/locexpr-data-member-location-lib.c

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/locexpr-data-member-location-lib.c`
Library half of a data-member-location-expression test: it includes `locexpr-data-member-location.h`, defines globals `g_A` and `g_B`, and exports `foo` returning `&g_B` and `bar` returning its argument. Important symbols are the struct instances and the `foo_label`/`bar_label` anchors; integration role is to provide real aggregate objects whose members can be addressed through DWARF location expressions.
