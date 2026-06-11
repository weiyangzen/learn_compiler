# Research: sources/elfutils/tests/funcscopes.c

Source group: `group-004723-918a61f438c1`
Grouped report: `Docs/researches/groups/group-004723-918a61f438c1_research.md`

## `sources/elfutils/tests/funcscopes.c`
Purpose: DWARF/Dwfl test driver for `dwarf_getscopes_die`, printing lexical scope chains and variables for each matched function DIE. Important symbols: `paddr` formats relocated PC ranges with source info from `dwfl_lineinfo`; `print_vars` walks child DIEs for `DW_TAG_variable`/`DW_TAG_formal_parameter` and also follows `DW_AT_abstract_origin`; `handle_function` filters names with `fnmatch`, calls `dwarf_getscopes_die`, and prints each returned DIE plus low/high PC. Dependencies: `dwfl_standard_argp`, `dwfl_nextcu`, `dwarf_getfuncs`, `dwfl_getsrc`, `dwfl_module_info`, and `system.h` `error()`. Integration role: exercises scope recovery against whole CUs/modules, including inline/abstract-origin cases and address bias handling. Risks/study notes: assumes `argv[0]` is safe after `argp_parse`, exits hard on any DWARF failure, and relies on reverse iteration of the returned scope array to print outer-to-inner nesting.
