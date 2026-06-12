# Research: sources/gcc/gcc/sanopt.cc

## Purpose
This file implements GCC's sanitizer optimization and expansion pass. It has two major responsibilities: remove redundant sanitizer checks in GIMPLE and then expand internal sanitizer functions and selected builtins into their lowered forms.

## Important APIs/data structures
- `struct sanopt_info` stores per-basic-block facts about freeing calls, dominator-path state, visitation, and event counters in `bb->aux`.
- `sanopt_tree_triplet` and `sanopt_tree_couple`, plus their hash traits, provide keys for deduplicating UBSan vptr and pointer-overflow checks.
- `class sanopt_ctx` owns hash maps for null, ASan, vptr, and pointer-overflow check tracking, plus counters for ASan access volume and `ASAN_MARK` presence.
- Core redundancy helpers:
  - `imm_dom_path_with_freeing_call`
  - `maybe_get_dominating_check`
  - `maybe_optimize_ubsan_null_ifn`
  - `maybe_optimize_ubsan_ptr_ifn`
  - `maybe_optimize_ubsan_vptr_ifn`
  - `maybe_optimize_asan_check_ifn`
  - `sanopt_optimize_walker`
  - `sanopt_optimize`
- ASan-mark cleanup helpers:
  - `sanitize_asan_mark_unpoison`
  - `sanitize_asan_mark_poison`
  - `maybe_contains_asan_check`
- Stack/addressability rewrite helpers:
  - `rewrite_usage_of_param`
  - `sanitize_rewrite_addressable_params`
- `pass_sanopt::execute` coordinates optimization, cleanup, threshold decisions, and final expansion of internal sanitizer calls.

## Control flow
- If optimization is enabled and relevant sanitizer flags are present, `pass_sanopt::execute` calls `sanopt_optimize`.
- `sanopt_optimize` allocates per-block aux data, computes dominators, and performs a dominator-tree walk from the entry block.
- `sanopt_optimize_walker` scans each statement in a block, updates freeing-call event counts, recognizes internal sanitizer functions, and selectively removes redundant checks using the hash-map state in `sanopt_ctx`.
- Redundancy logic is sanitizer-specific:
  - UBSan null checks compare pointer and alignment requirements.
  - UBSan pointer-overflow checks reason about signed offsets, base-object ranges, and dominating prior checks.
  - UBSan vptr checks deduplicate by a triplet of identifying operands.
  - ASan/HWASan checks consider access length, dominance, possible invalidation by freeing or volatile/asm memory effects, and alias-like reuse through a base address.
- After optimization, `pass_sanopt::execute` may insert dynamic shadow setup, prune unreachable `ASAN_MARK` poison/unpoison operations, and rewrite addressable parameters into local vars for stack instrumentation friendliness.
- The final block walk expands internal functions such as `IFN_UBSAN_*`, `IFN_ASAN_CHECK`, `IFN_HWASAN_CHECK`, `IFN_ASAN_MARK`, `IFN_ASAN_POISON`, and `IFN_HWASAN_MARK`, and can also instrument `BUILT_IN_UNREACHABLE` when `SANITIZE_UNREACHABLE` is active.

## Dependencies
- Includes a wide slice of GCC middle-end infrastructure: SSA, GIMPLE, CFG, dominators, walkers, hash traits, ASan and UBSan helpers, and varasm support.
- Calls sanitizer-specific expansion helpers declared elsewhere, such as `asan_expand_check_ifn`, `hwasan_expand_check_ifn`, `ubsan_expand_ptr_ifn`, and `asan_maybe_insert_dynamic_shadow_at_function_entry`.
- Uses runtime configuration via `flag_sanitize`, `flag_sanitize_recover`, `flag_sanitize_trap`, optimization level, and instrumentation threshold parameters.

## Integration points
- Registered as a `gimple_opt_pass` through `make_pass_sanopt`.
- Sits between sanitizer instrumentation generation and later generic GIMPLE/CFG cleanup, as shown by its use of `TODO_update_ssa`, `TODO_cleanup_cfg`, and optional `gsi_commit_edge_inserts()`.
- Cooperates with ASan/HWASan/UBSan internal function producers and the later code-generation path that consumes the lowered calls.

## Risks
- The pass uses detailed dominance and memory-effect heuristics; a wrong assumption can incorrectly delete a required sanitizer check, which is a silent soundness bug.
- `bb->aux` state and visitation bookkeeping are intricate, especially around `imm_dom_path_with_freeing_call`; maintenance errors can create nonlocal mis-optimizations.
- Pointer-overflow reasoning depends on offset sign, base-object derivation, and integer-width extension rules, making it sensitive to edge cases.
- The pass handles both optimization and lowering, so failures can blur phase boundaries and complicate debugging.

## Test/build signals
- Pass metadata requires `PROP_ssa | PROP_cfg | PROP_gimple_leh` and finishes with `TODO_update_ssa`, signaling deep IR mutation.
- The file emits dump output under `TDF_DETAILS`, which is useful for compiler-test diagnostics even though no local selftests are defined.
- Build success depends on a large set of sanitizer helper entry points and internal-function definitions being available and type-consistent.
