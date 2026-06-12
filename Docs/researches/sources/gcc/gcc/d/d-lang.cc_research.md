# Research: sources/gcc/gcc/d/d-lang.cc

## Purpose
This is the main D language hook implementation for GCC. It owns frontend/runtime initialization, option handling, parse/semantic/codegen orchestration, dependency-file generation, D-specific type hook behavior, declaration scope plumbing, exception metadata hooks, and registration of all D lang hooks.

## Important APIs/data structures
- Global state: `d_global_trees`, `doing_semantic_analysis_p`, `d_option`, `builtin_modules`, `current_binding_level`, `global_binding_level`, `global_context`, `global_declarations`, `d_keep_list`.
- Dependency helpers: `deps_add_target`, `deps_write_string`, `deps_write`.
- Initialization and options: `d_init_options`, `d_init_options_struct`, `d_option_lang_mask`, `d_input_charset_callback`, `d_init`, `d_init_ts`, `d_handle_option`, `d_post_options`.
- Module/build pipeline: `d_add_builtin_module`, `d_write_file`, `d_read_ddoc_files`, `d_generate_ddoc_file`, `d_parse_file`.
- Type hooks: `d_type_for_mode`, `d_type_for_size`, `d_type_promotes_to`, `d_types_compatible_p`, `d_classify_record`.
- Scope/decl hooks: `d_global_bindings_p`, `get_global_context`, `d_pushdecl`, `d_getdecls`, `d_finish_incomplete_decl`.
- Lang-specific payload helpers: `d_tree_size`, `d_print_xnode`, `d_tree_node_structure`, `build_lang_type`, `build_lang_decl`, `d_dup_lang_specific_decl`, `d_keep`.
- EH and metadata hooks: `d_eh_personality`, `d_build_eh_runtime_type`, `d_enum_underlying_base_type`, `d_get_sarif_source_language`.
- Final lang hook table at the bottom maps GCC `LANG_HOOKS_*` macros to these implementations and to functions from other D files.

## Control flow
Compiler startup begins with `d_init_options()`, which initializes runtime and DMD global state, seeds default frontend parameters, and resets D-specific option storage. `d_handle_option()` translates GCC command-line options into frontend flags. `d_post_options()` derives implied settings such as release-mode checks, BetterC restrictions, diagnostics display, and parser-visible environment state.

`d_init()` performs backend/frontend startup: initializes core DMD classes, input/diagnostic charset handling, binding levels, common tree nodes, builtin tables, exception cleanup mode, target setup, predefined versions, and import paths.

The main compilation pipeline is `d_parse_file()`. It creates `Module` objects for input files or stdin, reads and parses sources, optionally loads synthetic `__main`, emits `.di` headers early, imports all unconditional dependencies, runs semantic passes 1/2/3 plus deferred queues, scans queued modules for builtin mappings, rejects code generation on errors/warnings, writes dependency/json/ddoc/header outputs, optionally dumps AST text, and finally calls `build_decl_tree()` for codegen. It also handles cleanup paths like header deletion on failure and publishes accumulated `global_declarations` to GCC through `d_finish_compilation()`.

Outside the pipeline, this file answers GCC type queries (`d_type_for_mode`, `d_type_for_size`, promotions), tracks lexical/global declarations, relaxes aliasing assumptions for D, and provides EH/personality metadata and lang-specific tree sizing/copying.

## Dependencies
- DMD frontend subsystems for modules, docs, mangling, JSON, identifiers, conditions, templates, targets, diagnostics, and semantic passes.
- GCC core interfaces: options, lang hooks, trees, diagnostics, target hooks, debug hooks, output, printing, layout, and toplevel driver support.
- D bridge files: `d-tree.h`, `d-frontend.h`, plus lang-hook functions defined in `d-builtins.cc` and `d-gimplify.cc`.

## Integration points
- This file is the primary registration site for the D language frontend inside GCC.
- Calls into runtime allocation/init via `d-frontend.h`.
- Invokes builtin initialization from `d-builtins.cc`, import-path setup from `d-incpath.cc`, gimplification from `d-gimplify.cc`, and most tree-building/codegen through `build_decl_tree()` and related helpers.
- Exposes lang hooks used across GCC: builtin registration, parsing, option handling, type queries, EH personality, declaration collection, and more.

## Risks
- `d_parse_file()` is a long, stateful pipeline; small changes can disturb pass ordering, deferred semantic behavior, or cleanup logic.
- Error accounting merges DMD and GCC counts late, so suppression/promotion mismatches elsewhere can alter final exit behavior.
- The file deliberately disables some GCC assumptions, such as strict aliasing, to match D behavior; changing those hooks has broad optimization risk.
- BetterC mode, compile-import, generated header/doc/json outputs, and builtin scanning all share the same pipeline and can interfere if state is not reset correctly.

## Test/build signals
- End-to-end D compilation, semantic pass ordering, import handling, generated artifacts (`.di`, `.ddoc`, JSON, depfiles), and final object emission all depend on this file.
- Verbose mode emits pipeline stages (`parse`, `importall`, `semantic`, `semantic2`, `semantic3`, `code`) that make control-flow health visible.
- GCC lang-hook registration correctness is visible immediately: if this file is wrong, the frontend fails very early or cannot complete a normal compile.
