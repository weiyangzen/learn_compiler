# Research: sources/elfutils/libdw/dwarf_getmacros.c

Source group: `group-004710-886141200b86`
Grouped report: `Docs/researches/groups/group-004710-886141200b86_research.md`

## `sources/elfutils/libdw/dwarf_getmacros.c`
Full macro-unit iterator covering both legacy `.debug_macinfo` and DWARF5/GNU `.debug_macro`. Important internals are opcode-prototype tables (`Dwarf_Macro_Op_Table`), cached per-offset parsing, synthetic attributes for macro operands, token encoding with `DWARF_GETMACROS_START`, and the compatibility policy around opcode `0xff`. It integrates macro streams with line tables and CU context; risks include malformed custom opcode tables, imported unit semantics (`*_sup` is only partially noted), and caller confusion around resumable token encoding.
