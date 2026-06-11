# Research: sources/elfutils/libdw/dwarf_linefunctionname.c

Source group: `group-004710-886141200b86`
Grouped report: `Docs/researches/groups/group-004710-886141200b86_research.md`

## `sources/elfutils/libdw/dwarf_linefunctionname.c`
Returns a function-name string referenced by a line row’s NVIDIA extension field, validating that the offset lands in `.debug_str` and is NUL-terminated. It depends on `line->context` being set and on `dbg->sectiondata[IDX_debug_str]`. Risk is extension-specific semantics; non-NVIDIA producers will naturally return `NULL`.
