# Research: sources/elfutils/tests/addrscopes.c

Source group: `group-004721-93a6a0a63e21`
Grouped report: `Docs/researches/groups/group-004721-93a6a0a63e21_research.md`

## `sources/elfutils/tests/addrscopes.c`
- Purpose: exercises `dwarf_getscopes` by resolving scopes and visible variables for input addresses.
- Important symbols: `handle_address` uses `dwfl_addrdie` plus `dwarf_getscopes`; `print_vars` walks children and `DW_AT_abstract_origin`; `paddr` annotates ranges with source lines via `dwfl_getsrc`/`dwfl_lineinfo`.
- Dependencies: `libdwfl` for address-to-CU/line mapping and `libdw` DIE traversal.
- Integration role: tests lexical-scope reconstruction, abstract-origin propagation, and address-range reporting for debugging features like variable visibility.
- Risks: exits hard on lookup failures; only prints top-level variable/parameter children and abstract-origin children, so it is not a full semantic dump.
- Study notes: the stack of scopes is printed from outer to inner after reversing the returned array order; pay attention to `cubias` adjustments.
