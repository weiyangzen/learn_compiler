# Research: sources/gcc/gcc/gengtype.cc

## Purpose
`gengtype.cc` is GCC's main `gengtype` generator implementation. It parses a selected list of GCC source files for `GTY` metadata, builds an internal type graph, computes which types and globals participate in garbage collection or PCH support, and emits generated support files such as `gtype-desc.h`, `gtype-desc.cc`, language-specific `gtype-*.h` files, root tables, and plugin-specific output.

## Important APIs/Data Structures
The file owns most global state declared in `gengtype.h`:

- Input/output coordination: `output_files`, `header_file`, `base_files`, `plugin_output`, `plugin_files`, `gt_files`, `build_headers`, `lang_dir_names`.
- Parsed semantic state: `typedefs`, `structures`, `variables`.
- Build/runtime configuration: `srcdir`, `inputlist`, `read_state_filename`, `write_state_filename`, `backup_dir`, verbosity/debug flags, and `hit_error`.

Important constructors and semantic operations include:

- `read_input_list`, `input_file_by_name`, and filename helpers for source discovery and language bitmap assignment.
- `do_typedef`, `resolve_typedef`, `new_structure`, `find_structure`, `create_pointer`, `create_array`, `create_*_option`, and `note_variable` for building the type graph.
- `adjust_field_type`, `process_gc_options`, `set_gc_used_type`, and `set_gc_used` for normalizing parsed field semantics and computing reachability.
- `get_output_file_with_visibility`, `files_rules`, and supporting regex substitution logic for mapping source files to generated output files.
- `walk_type` plus multiple `process_field` callbacks for code generation traversal.
- `write_types`, `write_local`, `write_roots`, `write_rtx_next`, and `close_output_files` for final artifact emission.

Several internal structures shape generation behavior:

- `type` graphs represent scalars, strings, arrays, pointers, structs, unions, language-specific struct variants, callbacks, and user-managed structs.
- `files_rules` is a regex-driven routing table that decides which generated file can legally see declarations from a given source/header.
- `walk_type_data` and `write_types_data` parameterize recursive traversal so the same walker can emit GGC markers, PCH noters, local pointer walkers, and user-facing helpers.

## Control Flow
`main` is the orchestration entry point.

1. It initializes the program name, the unique-input-file hash table, special `this_file` and `system_h_file` records, and built-in scalar singletons.
2. `parse_program_options` configures normal mode, state-load mode, verbosity/debugging, backup handling, and optional plugin generation.
3. If `--read-state` is used, `read_state` reconstructs the type graph. Otherwise `read_input_list` parses the inputs file, seeds several hard-coded scalar typedefs that GCC source scanning cannot reliably see, and `parse_file` scans every listed source.
4. In plugin mode, additional plugin source files are parsed on top of the loaded state, and a single plugin output file is created.
5. `gen_rtx_next` computes special-case metadata for `rtx_def` traversal.
6. `set_gc_used` marks all reachable types starting from recorded globals, then a second pass forces `for_user` types to `GC_POINTED_TO`.
7. If `--write-state` was requested, the program serializes state and exits before any code generation.
8. Otherwise it opens base output files, emits marker/noter/local-walker code with `write_types` and `write_local`, emits global-root tables with `write_roots`, emits `rtx_next` helpers, and writes only changed files via `close_output_files`.

Inside that top-level flow, several sub-pipelines matter:

- Input-list parsing supports language sections like `[cp]`, deduplicates files via interned `input_file` nodes, and accumulates per-file language bitmaps.
- Type construction supports incomplete declarations, language-specific homonymous structs through `TYPE_LANG_STRUCT`, fake union creation for conditional fields, and limited template-instance support by converting template arguments into synthetic fields.
- Reachability analysis interprets `GTY` options such as `length`, `skip`, `callback`, `maybe_undef`, `nested_ptr`, and `ptr_alias` to decide whether pointees, arrays, subclasses, or aliases must be walked.
- Output routing uses lazily compiled regex rules plus action hooks to collapse multiple source/header inputs onto shared generated files.
- Code generation uses `walk_type` as a general recursive emitter that understands arrays, unions with discriminators, inheritance via `desc`/`tag`, nested-pointer conversions, atomic pointers, and length-based loops.

## Dependencies
The file depends on GCC host-side support headers and libraries: configuration headers, `errors.h`, `getopt.h`, `version.h`, `xregex.h`, `obstack.h`, `filenames.h`, and the `gengtype.h` contract. It also relies on externally implemented parser and state functions declared in the header:

- `parse_file`, `yybegin`, `yyend`, `yylex`
- `read_state`, `write_state`

Generated-output dependencies are embedded directly in `open_base_files`, which hard-codes the include list for `gtype-desc.cc` and appends `build_headers` discovered during input parsing.

## Integration Points
`gengtype.cc` is the hub between several GCC build-time subsystems:

- GCC source files annotated with `GTY` are the authoritative input.
- Parser/state companions populate and restore the same semantic graph.
- The build system provides either an input file list or a saved state file, plus optional plugin source files.
- Generated files feed GCC's garbage collector, PCH support, typed allocators, root tables, and plugin infrastructure.

The plugin path is especially explicit: plugin runs require a previously read state, parse only named plugin sources, and emit a single output file while returning `NULL` for non-plugin visibility requests.

## Risks
The generator carries several complexity hotspots:

- `TYPE_LANG_STRUCT` handling is intentionally intricate, cloning or chaining same-name aggregates per front-end language while preserving a top-level representative node.
- Template support is partial; unknown template instances are forced into `TYPE_USER_STRUCT`, and non-type template arguments may leave behind ignored undefined pseudo-types.
- Reachability is option-sensitive. Misapplied `length`, `maybe_undef`, `nested_ptr`, `atomic`, `tag`, or `desc` metadata can produce either hard errors or silently different traversal code.
- Output-file routing is regex- and ordering-dependent. A bad rule can redirect generated code to the wrong file or make visibility assumptions invalid.
- Correctness depends on hard-coded seed typedefs for GCC internals such as `CUMULATIVE_ARGS`, `REAL_VALUE_TYPE`, and `machine_mode`; missing similar cases would break parsing or emission.
- The tool intentionally prefers false positives in language/use analysis because false negatives can miss GC roots, which is more dangerous than extra generated code.

## Test/Build Signals
The source exposes clear build-time validation signals:

- It is a standalone host generator with explicit `--help`, `--version`, `--inputs`, `--read-state`, `--write-state`, `--plugin`, `--srcdir`, and `--backupdir` options.
- Many structural problems are converted into `fatal` or `error_at_line` diagnostics: duplicate type definitions, undefined reachable types, invalid option combinations, missing discriminators, inconsistent language coverage, and plugin-mode misuse.
- `close_output_files` compares buffers to on-disk outputs before rewriting, which minimizes unnecessary rebuild churn and is a signal that stable generated artifacts matter to the surrounding build.
- Debug and dump modes (`-D`, `-d`) provide internal-state inspection rather than automated tests.
- There are no embedded unit tests; practical validation is successful parsing/state writing, successful code generation, and downstream compilation/linking of the generated GC/PCH sources.
