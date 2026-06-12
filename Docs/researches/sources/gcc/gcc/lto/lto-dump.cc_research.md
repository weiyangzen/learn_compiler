# Research: sources/gcc/gcc/lto/lto-dump.cc

## Purpose
`lto-dump.cc` implements the `lto-dump` analysis tool. It reuses the normal LTO object-reading pipeline to inspect LTO objects and then emits symbol lists, specific symbol details, callgraph Graphviz output, GIMPLE bodies, or memory/statistics views instead of generating code.

## Important APIs/data structures
- `class symbol_entry` is the abstract base used for printable symbol rows. It wraps a `symtab_node`, computes display names with optional demangling, and prints the common columns.
- `class variable_entry` and `class function_entry` specialize size computation and dumping for `varpool_node` and `cgraph_node`.
- `size_compare` and `name_compare` support optional sorting of symbol lists.
- Dump entrypoints:
  - `dump_list_functions`
  - `dump_list_variables`
  - `dump_symtab_graphviz`
  - `dump_list`
  - `dump_symbol`
  - `dump_body`
  - `dump_tool_help`
- `lto_option_lang_mask` returns `CL_LTODump`, connecting the fake frontend to dump-tool option classification.
- `lto_main` is the tool’s operational entrypoint once command-line options are parsed by generic frontend code.

## Control flow
`lto_main` first forces `quiet_flag = true` and honors `-help` early. It then calls `lto_fe_init` and `read_cgraph_and_symbols` to load the supplied LTO objects into GCC’s symbol and tree structures. After the load, it dispatches based on the parsed dump flags.

If `-list` is requested, it builds vectors of `symbol_entry` objects from the cgraph or varpool, optionally forcing bodies for defined functions so size information is available, sorts them, and prints a table. If `-symbol=` is set, it scans all symtab nodes and prints debug output for the named symbol. If GIMPLE or tree statistics are requested, it validates whether GCC was configured with detailed stats support and either warns or emits the statistics. If `-dump-body=` is used, it finds the named defined function, materializes its untransformed body, and dumps it with flags parsed from `-dump-level=`. `-callgraph` emits Graphviz by delegating to `symtab->dump_graphviz`. If no recognized output mode is active, the tool falls back to the help text.

The tool exits immediately with `SUCCESS_EXIT_CODE` after producing output rather than returning into the normal compilation pipeline.

## Dependencies
- Reuses the heavy LTO load path through `lto-common.h`.
- Depends on core GCC IR facilities: tree/GIMPLE CFG dumping, cgraph/varpool iteration, dump flag parsing, and symtab debug printers.
- Uses dump-tool-specific option globals such as `flag_lto_dump_list`, `flag_lto_dump_symbol`, `flag_lto_size_sort`, and `flag_dump_body`, which are defined elsewhere in the option machinery.

## Integration points
- `lto_main` is installed as `LANG_HOOKS_PARSE_FILE` by `lto-lang.cc`, so the generic GCC driver/frontend path can treat `lto-dump` like a language frontend.
- Because it calls `read_cgraph_and_symbols`, any changes in object loading, decl merging, or summary reading affect dump fidelity immediately.
- `symtab->debug`, `debug_function`, and `dump_graphviz` are the main bridges into existing GCC introspection infrastructure.

## Risks
- Some output paths force body materialization (`get_untransformed_body`) for all defined functions, which can make large dumps expensive.
- Sorting helpers repeatedly allocate names through `get_name`; if used carelessly or modified, they could become allocation-heavy or leak-prone.
- Statistics modes depend on GCC being configured with `--enable-gather-detailed-mem-stats`; otherwise the tool only warns, so user expectations can diverge from build capabilities.
- The command dispatch is flag-driven and mostly mutually exclusive; adding new dump modes without careful precedence review could shadow existing behavior.

## Test/build signals
- The built-in usage banner documents the supported subcommands and is the first validation point for CLI wiring.
- Error paths are explicit for bad dump levels and missing target functions.
- Successful output in list, symbol, body, and callgraph modes demonstrates that the shared `read_cgraph_and_symbols` loader can be reused outside code generation.
