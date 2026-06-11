# Research: sources/elfutils/tests/aggregate_size.c

Source group: `group-004721-93a6a0a63e21`
Grouped report: `Docs/researches/groups/group-004721-93a6a0a63e21_research.md`

## `sources/elfutils/tests/aggregate_size.c`
- Purpose: prints `dwarf_aggregate_size` for top-level `DW_TAG_variable` DIEs in each CU discovered through DWFL.
- Important symbols: `print_var_type_size` resolves `DW_AT_type` then calls `dwarf_aggregate_size`; `main` iterates CUs with `dwfl_nextcu`.
- Dependencies: `libdw` type-size logic and `dwfl_standard_argp`.
- Integration role: narrow regression test for aggregate-size computation over real CU traversal.
- Risks: only scans sibling DIEs directly under each CU child; if `dwarf_child` fails or non-variable nesting matters, coverage is shallow; missing explicit `return` in `main` relies on C implicit zero.
- Study notes: useful when touching type-size logic for arrays/structs/unions but not a full type walker.
