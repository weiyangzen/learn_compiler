# Research: sources/gcc/gcc/gimple-low.cc

## Purpose
`gimple-low.cc` implements the lowering pass from High GIMPLE to Low GIMPLE. Its job is to remove structural GIMPLE forms that are too rich for later CFG-oriented passes, normalize control flow around returns and exception constructs, lower selected builtins and assumptions, preserve or rebuild block metadata, and leave the function body in a simpler form suitable for the rest of GCC's middle end.

## Important APIs and data structures
- `struct return_statements_t`: pairs a synthetic label with one representative `greturn` used to merge identical returns.
- `struct lower_data`: carries the current lexical block, a vector of delayed returns, and a `cannot_fallthru` flag during recursive lowering.
- `lower_function_body ()`: top-level body-lowering driver for `current_function_decl`.
- `lower_sequence`, `lower_stmt`, `lower_gimple_bind`, `lower_try_catch`, `lower_gimple_return`: the recursive lowering core.
- `lower_assumption (...)` plus helper types `lower_assumption_data`, `find_assumption_locals_r`, `assumption_copy_decl`, `adjust_assumption_stmt_r`, `adjust_assumption_stmt_op`: rewrites `GIMPLE_ASSUME` into an internal call carrying an artificial helper function.
- `lower_builtin_setjmp`, `lower_builtin_posix_memalign`, `lower_builtin_assume_aligned`: specialized builtin canonicalizations performed during lowering.
- `gimple_stmt_may_fallthru`, `gimple_seq_may_fallthru`, and `gimple_try_catch_may_fallthru`: exported control-flow queries used both internally and by other code through `gimple-low.h`.
- `record_vars_into` and `record_vars`: exported helpers for registering local declarations with a function.
- `pass_lower_cf` / `make_pass_lower_cf`: pass wrapper exposing the `"lower"` GIMPLE pass.

## Control flow
`lower_function_body` assumes the gimplifier produced a single outer `GIMPLE_BIND`, initializes `lower_data`, lowers that bind recursively, and then performs whole-function cleanup. Cleanup includes removing stale debug-marker bookkeeping, synthesizing an implicit `return;` when the function can fall off the end, appending representative return statements collected during lowering, replacing the function body with the lowered sequence, diagnosing illegal cross-boundary references to labels captured inside `assume` expressions, and restoring block-subblock order.

The recursive work happens in `lower_sequence` and `lower_stmt`. `lower_stmt` dispatches on `gimple_code` and keeps a conservative `cannot_fallthru` approximation so unreachable trailing returns can be removed early. `GIMPLE_BIND` nodes are flattened by `lower_gimple_bind`: it records local variables into the function, updates block nesting, lowers the body, then splices the body statements in place and deletes the wrapper bind. `GIMPLE_TRY_CATCH` is lowered by recursively lowering the try and handlers while recomputing whether the construct can fall through. `GIMPLE_TRY_FINALLY` keeps the statement form but lowers both sub-sequences and recomputes fallthrough based on both halves.

Return normalization is handled by `lower_gimple_return`. When a new return value pattern appears, it creates a synthetic label and stores the original return statement in `data->return_statements`; otherwise it reuses an existing representative. In either case the original site becomes a `goto` to the shared return block, which is emitted at function end by `lower_function_body`.

Builtin lowering is tightly integrated into `lower_stmt`. `__builtin_setjmp` is expanded into setup, synthetic labels, receiver handling, and result assignments so CFG creation can model abnormal control transfer explicitly. `posix_memalign` is rewritten so successful allocations immediately feed `__builtin_assume_aligned`, exposing pointer alignment to later propagation. When optimization is disabled, `__builtin_assume_aligned` is not removed but its alignment facts are copied into pointer info so later phases still know the result alignment.

`GIMPLE_ASSUME` receives the most elaborate lowering. `lower_assumption` creates an artificial local helper function, copies the assume body into it, remaps local variables and SSA names, strips debug statements, converts jumps or returns that escape the assume body into `return false`, prepends `guard = false`, appends `return guard`, registers the helper in the call graph, and finally replaces the original `GIMPLE_ASSUME` with an internal `IFN_ASSUME` call whose first operand is the helper address and whose remaining operands materialize referenced outer variables.

## Dependencies
- Core GIMPLE IR, statement builders, and iterators: `gimple.h`, `gimple-iterator.h`, `gimple-walk.h`, `gimple-fold.h`.
- Function, block, and declaration infrastructure: `tree.h`, `tree-inline.h`, `tree-nested.h`, `cgraph.h`, `attribs.h`.
- SSA and pointer facts: `tree-ssa.h`, `tree-ssanames.h`, `value-range.h`.
- Builtin and call lowering support: `calls.h`, `stringpool.h`.
- Diagnostics and prediction hooks: `diagnostic-core.h`, `predict.h`, `gimple-predict.h`.
- Pass plumbing: `tree-pass.h`, plus `gimple-low.h` for exported helpers.

## Integration points
- Registered as GIMPLE pass `"lower"` providing `PROP_gimple_lcf`, which marks the transition to low control-flow form.
- Assumes the gimplifier has already produced a single top-level `GIMPLE_BIND`, making this pass a strict downstream consumer of gimplification.
- Produces lower-level control-flow shapes expected by EH lowering, CFG creation, SSA construction, and later optimization passes.
- Creates new helper functions for assumptions and immediately inserts them into the call graph via `cgraph_node::add_new_function`.
- Updates block trees and local-declaration tables so downstream debug, inlining, and code-generation stages see coherent scope metadata despite bind elimination.

## Risks
- The pass mixes structural normalization with targeted builtin rewriting, so regressions can surface either as malformed CFG/SSA or as missed semantic annotations such as alignment facts.
- `cannot_fallthru` is intentionally conservative; if it becomes too optimistic, the pass could delete reachable returns or underrepresent EH edges.
- Assumption lowering performs complex declaration remapping across a synthesized function boundary. Bugs there would likely appear as invalid SSA references, escaped labels, or wrong capture semantics.
- Return merging must preserve source-location behavior for coverage and debugging; the file explicitly clears locations in representative returns to avoid distorted coverage data.
- Because `GIMPLE_BIND` nodes are removed, block tree maintenance is entirely manual here. Any mismatch between block links and statement blocks could leak into diagnostics or debug info.

## Test/build signals
- `pass_data_lower_cf` declares a `GIMPLE_PASS` named `"lower"` and provides `PROP_gimple_lcf`, so pipeline tests can treat this file as the transition into low GIMPLE form.
- The file contains many `gcc_assert` and `gcc_unreachable` checks around expected pre-lowered forms, making self-checking builds a strong signal for protocol mismatches with earlier passes.
- Builtin-specific lowering paths depend on flags such as `flag_tree_bit_ccp` and `optimize`, so coverage should exercise both optimized and unoptimized builds.
- `gimple_stmt_may_fallthru` and `gimple_seq_may_fallthru` are exported utility functions; unit or verifier-style users can treat them as the public behavioral surface of this file.
- The assumption path records diagnostics for illegal label capture and registers new cgraph nodes, so tests that use `[[assume]]`-style constructs should validate both transformed IR shape and emitted diagnostics.
