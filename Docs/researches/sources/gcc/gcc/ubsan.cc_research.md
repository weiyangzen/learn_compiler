# Research: sources/gcc/gcc/ubsan.cc

## Purpose
This file implements GCC's UndefinedBehaviorSanitizer instrumentation logic for GIMPLE. It expands sanitizer internal functions, synthesizes runtime descriptor objects, inserts runtime handler calls or traps, and registers the `ubsan` optimization pass that walks functions and injects checks.

## Important APIs/Data Structures
Important data structures include `tree_type_map` plus `tree_type_map_cache_hasher` for caching descriptor declarations by type, and cached trees such as `ubsan_type_descriptor_type`, `ubsan_source_location_type`, and `ubsan_vptr_type_cache_decl`. Important APIs include `ubsan_encode_value`, `sanitize_unreachable_fn`, `is_ubsan_builtin_p`, the IFN expanders `ubsan_expand_bounds_ifn`, `ubsan_expand_null_ifn`, `ubsan_expand_objsize_ifn`, `ubsan_expand_ptr_ifn`, and `ubsan_expand_vptr_ifn`, plus helpers such as `ubsan_build_overflow_builtin` and `ubsan_instrument_float_cast`.

## Control Flow
The file mixes reusable builders with a pass driver. Descriptor-building helpers lazily create and cache type metadata nodes and source-location records. `ubsan_encode_value` canonicalizes values into pointer-sized or by-reference forms depending on type width and compilation phase. The IFN expanders transform internal sanitizer calls into CFG-level conditionals: they split blocks, create then/fallthrough edges, emit either traps or `__ubsan_handle_*` runtime calls, remove the internal call, and update dominance or EH state as needed. The main pass is `pass_ubsan::execute`, which walks every statement in every basic block, skips debug/clobber statements, and conditionally invokes instrumentation helpers for signed overflow, null/alignment, bool/enum loads, nonnull arguments, builtins, nonnull returns, object size checks, and pointer overflow. After each block it purges dead EH edges and requests CFG cleanup when necessary.

## Dependencies
This file depends on broad GCC middle-end infrastructure: tree and GIMPLE builders, CFG manipulation, SSA, callgraph edges, object-size analysis, target hooks, language hooks, real/decimal arithmetic helpers, sanitizer builtin initialization, and GCC garbage-collected hash tables. It also consumes sanitizer option flags such as `flag_sanitize_trap` and `flag_sanitize_recover`.

## Integration Points
`pass_ubsan` plugs into the GIMPLE pass pipeline and is gated by active sanitizer flags. The file also cooperates with other passes that emit internal sanitizer functions, with runtime library ABIs for libubsan, with front ends that need float-cast or unreachable instrumentation builders, and with callgraph construction through explicit edge creation for synthesized calls.

## Risks
This is one of the more fragile instrumentation files in GCC. Many helpers rewrite CFG shape, rely on subtle location and type metadata encoding, and must preserve original program semantics aside from the added checks. Incorrect dominance updates, misplaced EH cleanup, or wrong type descriptors can cause wrong-code, malformed IR, or runtime ABI mismatch. The file also contains many sanitizer-flag combinations, so trap vs recover behavior can be easy to regress.

## Test/Build Signals
The strongest signals are sanitizer tests that exercise specific undefined-behavior categories and checked builds that verify CFG and SSA integrity. Build failures can also come from mismatched builtin declarations or GTY metadata. There are no local selftests in this file, so correctness is mostly validated through the sanitizer test suites and middle-end invariants.
