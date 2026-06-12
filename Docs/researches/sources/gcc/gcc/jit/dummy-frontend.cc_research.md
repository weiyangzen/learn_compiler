# Research: sources/gcc/gcc/jit/dummy-frontend.cc

## Purpose
`dummy-frontend.cc` provides the fake GCC language frontend that libgccjit uses to enter the normal GCC middle-end without parsing source text. Its job is to register language hooks, initialize tree nodes and builtins, replay the JIT recording through `active_playback_ctxt`, and translate frontend diagnostics and target builtin metadata into forms the JIT layer can consume.

## Important APIs/Data Structures
- `hash_map<nofree_string_hash, tree> target_builtins` caches target builtin `FUNCTION_DECL`s by name for later lookup in playback.
- `std::unordered_map<std::string, recording::function_type*> target_function_types` caches recording-side signatures for target builtins so recording-time type checks can use playback-discovered information.
- `recording::context target_builtins_ctxt{NULL}` is a standalone context used to manufacture recording type objects for the target builtin cache.
- `jit_attribute_table`, `jit_gnu_attributes`, and `jit_format_attributes` define the subset of GNU/function attributes the JIT frontend recognizes.
- `jit_diagnostic_listener : diagnostics::text_sink` intercepts GCC diagnostics, formats them as text, and forwards them to `playback::context::add_diagnostic`.
- `jit_root_tab` plus `my_ggc_walker` register a GC root hook that delegates marking to `active_playback_ctxt->gt_ggc_mx()`.
- `tree_type_to_jit_type(tree)` converts GCC `tree` types back into libgccjit recording types, including vectors, pointers, scalars, and selected qualifiers.

## Control Flow
`jit_langhook_init()` is the main entry point during compiler startup. It registers the custom GC root table once, installs diagnostic callbacks/sink objects onto `global_dc`, builds common tree nodes and builtin nodes, clears and repopulates the target builtin cache, sets MPFR precision, and asks the target backend to initialize its builtins. Later, `jit_langhook_parse_file()` does not parse a file; it simply calls `active_playback_ctxt->replay()`.

Attribute processing is mostly validation and flag mutation. Each `handle_*_attribute` function checks node shape, sets bits like `DECL_PURE_P`, `DECL_UNINLINABLE`, `TREE_NOTHROW`, or `DECL_VISIBILITY`, and reports ignored/invalid usage through GCC warnings/errors. These handlers must match attribute names emitted by `jit-playback.cc` when user code requests libgccjit function or variable attributes.

Target builtin reflection flows through `jit_langhook_builtin_function(tree decl)`. Every discovered target builtin declaration is inserted into `target_builtins`, then its function type is walked and converted into recording-side parameter/return types via `tree_type_to_jit_type`. Unsupported target types either return `NULL` quietly or abort if the active playback context requested strict failure for unsupported target builtins.

## Dependencies
- GCC frontend/runtime headers: `langhooks.h`, `langhooks-def.h`, `diagnostic.h`, `attribs.h`, `cgraph.h`, `stor-layout.h`, `stringpool.h`, `options.h`, `print-tree.h`.
- JIT internals: [`jit-playback.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/jit/jit-playback.h), recording types reachable through that header, and `JIT_LOG_SCOPE` from [`jit-logging.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/jit/jit-logging.h).
- MPFR for frontend floating-constant defaults.
- GCC GC infrastructure through `ggc_root_tab`.

## Integration Points
- `LANG_HOOKS_INIT`, `LANG_HOOKS_PARSE_FILE`, `LANG_HOOKS_TYPE_FOR_MODE`, `LANG_HOOKS_BUILTIN_FUNCTION`, and attribute hooks bind this file into GCC’s frontend extension points.
- [`jit-playback.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/jit/jit-playback.cc) depends on `active_playback_ctxt`, `target_builtins`, and the attribute table semantics established here.
- [`jit-builtins.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/jit/jit-builtins.cc) relies on builtin nodes existing after `build_common_builtin_nodes()` and `targetm.init_builtins()`.
- Diagnostic forwarding bridges GCC’s normal diagnostic pipeline back into the libgccjit recording context so API callers see compiler errors.

## Risks
- `tree_type_to_jit_type` has explicit FIXME paths for `REFERENCE_TYPE`, `RECORD_TYPE`, and `dfloat128_type_node`; these can misrepresent target builtins.
- The target builtin type cache is global process state; it assumes the single active playback model and would be fragile under concurrent or re-entrant frontend initialization.
- Attribute support is selective. If playback emits an attribute that is not declared here, GCC attribute attachment can silently degrade or fail.
- Several handlers use `gcc_unreachable()`/assertions for malformed shapes, so mismatches between recording/playback assumptions can terminate rather than report recoverable errors.

## Test/Build Signals
- Build-time signal: this file must compile as a valid GCC frontend module and satisfy `LANG_HOOKS_INITIALIZER`, gengtype includes, and GC root registration requirements.
- Runtime signal: successful JIT compilation requires `jit_langhook_init()` to populate builtin/type state and `jit_langhook_parse_file()` to reach `playback::context::replay()`.
- Diagnostic signal: errors from attribute misuse, unsupported target builtin types, or replay failures should surface through `jit_diagnostic_listener` into the JIT error list rather than only on stderr.
