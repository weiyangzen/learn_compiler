# Research: sources/gcc/gcc/algol68/a68-lang.cc

## Purpose
`a68-lang.cc` is the Algol 68 front end's bridge into GCC's language-hook interface. It initializes front-end global state, defines Algol 68 scalar type nodes, handles language options, installs builtins, runs parsing and lowering, and exposes type/declaration compatibility and scope behavior to the rest of GCC.

## Important APIs and data structures
- `A68_T a68_common`: shared front-end state container used through `A68_JOB`-style macros from `a68.h`.
- `struct lang_type`, `struct lang_decl`, `struct lang_identifier`, `struct language_function`: GC-tracked per-tree front-end payloads.
- `a68_build_lang_type`, `a68_build_lang_decl`, `a68_type_moid`: attach and recover Algol `MOID_T` / `NODE_T` metadata from GCC tree nodes.
- `a68_build_a68_type_nodes`: binds standard Algol scalar modes to GCC builtin tree types such as `boolean_type_node`, `integer_type_node`, `float_type_node`, and target-sized integer variants.
- `a68_init`, `a68_parse_file`: main lifecycle entry points for initialization and compilation.
- `a68_type_for_mode`, `a68_type_for_size`: answer backend requests for target modes and precisions using Algol front-end types.
- `pushdecl`, `a68_getdecls`, `a68_global_bindings_p`: scope/declaration integration with GCC's binding model.
- Option handlers: `a68_handle_runtime_check_option`, `a68_handle_option`, `a68_init_options_struct`, `a68_post_options`.

## Control flow
- Startup enters `a68_init`, which builds common tree nodes, creates Algol scalar type bindings, initializes builtin nodes, installs Algol-required GCC builtins, initializes range/binding management, and selects `size_type_node`.
- Option processing seeds module-file maps in `a68_init_options`, then applies Algol-specific switches in `a68_handle_option`, especially `-fcheck`, `-fmodules-map*`, stropping, include/import paths, and strictness.
- `a68_parse_file` enforces exactly one input file, invokes `a68_parser`, optionally dumps modes/AST, lowers modes with `a68_lower_moids`, lowers the parsed program with `a68_lower_top_tree`, emits module exports, and wraps up accumulated global declarations through `wrapup_global_declarations`.
- Scope-sensitive hooks such as `pushdecl` route declarations either into `A68_GLOBAL_DECLARATIONS` or the current range managed by lower-level code.

## Dependencies
- Heavy GCC integration through `langhooks.h`, `langhooks-def.h`, `tree.h`, `stor-layout.h`, `opts.h`, `target.h`, and GCC builtin/type globals.
- Front-end services from `a68.h`, especially parser entry points, dump helpers, mode comparisons, range management, module-map parsing, export emission, and `A68_*` globals.

## Integration points
- Registers the full `lang_hooks` table consumed by GCC.
- Hands control to parser/lowering code in other Algol 68 source files via `a68_parser`, `a68_lower_moids`, and `a68_lower_top_tree`.
- Supplies backend-visible type answers for target modes, integer sizes, declaration printing, and type compatibility.
- Feeds debug infrastructure through `debug_hooks->register_main_translation_unit`.

## Risks
- `a68_type_moid` assumes every queried type already carries `TYPE_LANG_SPECIFIC`; callers that bypass normal lowering will trip assertions.
- Type-size selection for long and long-long Algol modes depends on target builtin type widths and can collapse distinct Algol modes onto the same GCC type on narrow targets.
- `a68_parse_file` is single-input only; multi-file packets must be orchestrated elsewhere.
- `convert` is intentionally unreachable, so accidental generic conversion paths from GCC into this hook would fail hard.

## Test/build signals
- Debug-time correctness is signaled with `gcc_assert`, `gcc_unreachable`, and `fatal_error`.
- Successful build integration depends on GCC invoking `LANG_HOOKS_INIT`, `LANG_HOOKS_PARSE_FILE`, and declaration/type hooks without unexpected fallbacks.
- Runtime-check defaults are visible in `a68_init_options_struct`: assertions enabled, bounds checking enabled, nil checking disabled, strict mode disabled.
- Global lowering success is indirectly signaled by reaching `wrapup_global_declarations` after parse/lower phases without incrementing `ERROR_COUNT`.
