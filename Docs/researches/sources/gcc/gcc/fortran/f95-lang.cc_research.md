# Research: sources/gcc/gcc/fortran/f95-lang.cc

## Purpose

`f95-lang.cc` is the GNU Fortran frontend's bridge into the GCC middle end. It defines the Fortran `lang_hooks`, initializes frontend and backend-visible declarations, manages simplified binding levels for GCC tree declarations, registers built-in functions, configures Fortran tree node support, and performs frontend lifecycle work around parsing and final global declaration processing.

The file does not implement Fortran parsing or semantic analysis itself. Instead, it wires the Fortran frontend into GCC's generic compilation pipeline and supplies the declarations and hooks that later Fortran translation and middle-end passes expect.

## Important APIs and Data Structures

- `lang_hooks` is initialized from `LANG_HOOKS_INITIALIZER` after overriding many hooks with Fortran-specific functions, including initialization, finishing, parsing, type queries, OpenMP/OpenACC hooks, builtin registration, array descriptor info, attribute tables, and SARIF source-language reporting.
- `lang_identifier`, `lang_tree_node`, and `language_function` provide Fortran-specific GC-tracked language tree/function state. `language_function` stores the active `binding_level` for nested function state.
- `binding_level` records declarations for a lexical contour with `names`, `blocks`, `level_chain`, and `reversed`. `current_binding_level`, `global_binding_level`, and `free_binding_level` maintain the binding stack.
- Declaration-scope APIs include `global_bindings_p`, `getdecls`, `pushlevel`, `poplevel`, `pushdecl`, and `pushdecl_top_level`.
- Frontend lifecycle APIs include `gfc_init`, `gfc_finish`, `gfc_be_parse_file`, `gfc_create_decls`, `gfc_init_decl_processing`, `gfc_init_builtin_functions`, `gfc_builtin_function`, `gfc_init_ts`, and `gfc_maybe_initialize_eh`.
- Attribute support is provided through `gfc_gnu_attributes`, `gfc_gnu_attribute_table`, and `gfc_attribute_table`, with a no-op handler for OpenMP/OpenACC declare-target/function attributes that have already been interpreted elsewhere.

## Control Flow

Compiler startup enters through the `LANG_HOOKS_INIT` hook, implemented as `gfc_init`. It sets up line maps or the C preprocessor depending on preprocessing mode, initializes declaration processing, clears static constructor state, completes CPP setup when needed, initializes core Fortran frontend state, opens the input file through `gfc_new_file`, and returns false for preprocess-only mode.

Parsing enters through `LANG_HOOKS_PARSE_FILE`, implemented as `gfc_be_parse_file`. It first calls `gfc_create_decls`, which initializes GCC builtins, Fortran runtime/IO builtin declarations, frontend constants, and the translation-unit declaration. It then calls `gfc_parse_file` and `gfc_generate_constructors`. After parsing, it unwinds to the global binding level, submits all global declarations through `rest_of_decl_compilation`, switches diagnostics back with `gfc_diagnostics_finish`, and calls `global_decl_processing`.

Finishing enters through `LANG_HOOKS_FINISH`, implemented as `gfc_finish`. It shuts down CPP support, finalizes frontend state, and releases include paths.

Declaration processing starts in `gfc_init_decl_processing`. It clears current function and binding state, creates the global binding level, builds common tree nodes, and initializes Fortran kinds, types, and C interoperability kinds. Declarations are subsequently pushed into the active binding level with `pushdecl` or into the global binding level with `pushdecl_top_level`; `poplevel` builds GCC `BLOCK` nodes when needed and attaches them to enclosing scopes or the current function.

Builtin initialization is concentrated in `gfc_init_builtin_functions`. It builds function types for real and complex math families, defines math builtins from `mathbuiltins.def`, manually registers additional math, bit, allocation, classification, trap, alignment, FMA, emulated TLS, sync, OpenACC, and OpenMP builtins, then calls `build_common_builtin_nodes` and `targetm.init_builtins`. The helper `gfc_define_builtin` creates each builtin declaration, applies call flags, and installs it with `set_builtin_decl`.

Tree-structure initialization in `gfc_init_ts` marks `NAMESPACE_DECL` as containing the required GCC tree substructures. Exception cleanup support is lazily enabled by `gfc_maybe_initialize_eh`, which calls `using_eh_for_cleanups` only once when exceptions are enabled.

## Dependencies

- GCC infrastructure headers: `config.h`, `system.h`, `coretypes.h`, `target.h`, `function.h`, `tree.h`, `stringpool.h`, `diagnostic.h`, `langhooks.h`, `langhooks-def.h`, `toplev.h`, `debug.h`, `cpp.h`, and `attribs.h`.
- Fortran frontend headers: `gfortran.h`, `trans.h`, `trans-types.h`, and `trans-const.h`.
- Builtin definition tables: `types.def`, `mathbuiltins.def`, `../sync-builtins.def`, and `../omp-builtins.def`.
- Generated GC/type files: `gt-fortran-f95-lang.h` and `gtype-fortran.h`.
- External Fortran frontend functions supplied by other files include option hooks, CPP helpers, parsing, constructor generation, diagnostics, type selection, OpenMP/OpenACC hooks, runtime declaration building, constants initialization, and kind/type initialization.
- GCC middle-end facilities used include tree node builders, builtin registration, declaration finalization, debug hooks, global declaration processing, target builtin initialization, and exception-cleanup setup.

## Integration Points

- The `LANG_HOOKS_*` macro overrides are the primary integration contract with GCC. They connect the Fortran frontend to option handling, preprocessing, parsing, type lookup, OpenMP/OpenACC lowering decisions, builtin handling, diagnostics metadata, attribute tables, and array descriptor introspection.
- `gfc_be_parse_file` is the handoff point from frontend parsing to middle-end global declaration processing. Its `rest_of_decl_compilation` loop is important because the Fortran frontend delays global/static variable finalization until after the full file is parsed.
- Binding-level APIs are used by Fortran translation code when emitting GCC tree declarations and lexical blocks.
- Builtin declarations created here are consumed by Fortran intrinsic lowering, runtime calls, OpenMP/OpenACC expansion, sync operations, allocation code, emulated TLS support, and target-specific builtin handling.
- The SARIF hook reports the source language as Fortran for GCC diagnostic output that emits SARIF metadata.

## Risks

- Hook definitions are broad. A missing or incorrect hook can break frontend startup, option processing, OpenMP/OpenACC behavior, builtin lookup, diagnostics, or later middle-end assumptions.
- Builtin registration must match GCC's builtin enums, type tables, target capabilities, option flags, and attributes. Wrong function types or overly strong `ECF_CONST`/`ECF_PURE` flags can cause miscompilation.
- `gfc_init_builtin_functions` conditionally registers OpenACC/OpenMP builtins based on flags. Feature additions must preserve the split between GOACC and GOMP builtins and compiler-only builtins.
- Binding-level handling is simplified but still drives debug/block structure. Incorrect `pushlevel`/`poplevel` behavior can lose declarations, assign wrong contexts, or produce bad debug information.
- The global finalization loop in `gfc_be_parse_file` is order-sensitive because emulated TLS lowering needs all TLS variables before `global_decl_processing`.
- CPP and line-map initialization differ between preprocessed and non-preprocessed input; changes can alter diagnostic locations or preprocessing-only behavior.

## Test/Build Signals

- This file is compiled into the GCC Fortran frontend. Build failures commonly appear as missing hook symbols, builtin enum/type mismatches, or generated GC/type include issues.
- Frontend smoke tests should compile simple Fortran programs, preprocess-only invocations, code using modules/includes, and programs with global/static variables.
- Builtin-sensitive tests include math intrinsics, complex math, exponentiation, bit intrinsics such as POPCNT/LEADZ/TRAILZ, allocation, IEEE/FP classification, OpenMP/OpenACC code paths, sync builtins, and emulated TLS targets.
- Scope/debug-sensitive tests should include nested procedures, local declarations, global COMMON/static objects, and debug-info generation.
- Option-sensitive checks should cover preprocessing modes, `-fopenmp`, `-fopenmp-simd`, `-fopenacc`, `-ftree-parallelize-loops`, exception-enabled cleanup paths, rounding-math behavior, and SARIF diagnostics.
