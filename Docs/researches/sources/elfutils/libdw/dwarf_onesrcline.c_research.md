# Research: sources/elfutils/libdw/dwarf_onesrcline.c

Source group: `group-004711-3097eadec8ef`
Grouped report: `Docs/researches/groups/group-004711-3097eadec8ef_research.md`

## `sources/elfutils/libdw/dwarf_onesrcline.c`
Purpose: indexed accessor for one line-table row in a CU. Important symbols: `dwarf_onesrcline`, `lines->nlines`, `lines->info[idx]`, `DWARF_E_INVALID_LINE_IDX`. Dependencies/integration: pairs with `dwarf_getsrclines`; structure definitions live in `libdwP.h`. Risks/study notes: same pattern as `dwarf_onearange`; callers must distinguish `NULL` from bad index vs absent table.
