# Research: sources/elfutils/libdw/dwarf_macro_getsrcfiles.c

Source group: `group-004710-886141200b86`
Grouped report: `Docs/researches/groups/group-004710-886141200b86_research.md`

## `sources/elfutils/libdw/dwarf_macro_getsrcfiles.c`
Finds or caches the `Dwarf_Files` table associated with a macro unit’s referenced line table (`table->line_offset`). It depends on `Dwarf_Macro_Op_Table` carrying `dbg`, `comp_dir`, address size, and on `__libdw_getsrcfiles`; `macro_lock` protects lazy initialization. Risk is that macro units obtained without proper CU context may have ambiguous `comp_dir`, which the comments explicitly call out.
