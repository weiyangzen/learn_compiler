# Research: sources/binutils-gdb/gdb/mi/mi-symbol-cmds.c

Source group: `group-000330-12dbb28d654a`
Grouped report: `Docs/researches/groups/group-000330-12dbb28d654a_research.md`

## `sources/binutils-gdb/gdb/mi/mi-symbol-cmds.c`
- Purpose: MI-facing symbol query commands for line tables, functions, variables, types, and module-grouped symbol searches.
- Important symbols/config: `mi_cmd_symbol_list_lines`, `mi_symbol_info`, `parse_max_results_option`, `mi_info_functions_or_variables`, `mi_info_module_functions_or_variables`, and output helpers `output_debug_symbol` / `output_nondebug_symbol`.
- Dependencies: symbol tables (`symtab`, `objfiles`), source lookup, global/module symbol search helpers, and `mi_getopt` for option parsing.
- Integration role: exposes symbol database queries in structured MI output, separating debug symbols from minimal/nondebug symbols and grouping module results by module then source file.
- Risks: ordering assumptions matter: `mi_symbol_info` expects `global_symbol_searcher` results already grouped as debug first, then nondebug; module output helpers assume search results are sorted by module and symtab.
- Study notes: good entry points are `mi_cmd_symbol_info_functions` and `mi_cmd_symbol_info_modules`; they show the option grammar and expected MI result shapes.
