# Research: sources/gcc/gcc/analyzer/setjmp-longjmp.cc

## Purpose
`setjmp-longjmp.cc` models non-local control flow for `setjmp`/`sigsetjmp` and `longjmp`/`siglongjmp`. It teaches the analyzer how to store a saved environment in a `jmp_buf`, rewind the symbolic stack when a `longjmp` occurs, and emit diagnostics when the saved environment has gone stale.

## Important APIs and data structures
- `is_setjmp_call_p` and `is_longjmp_call_p` recognize the supported libc entry points and enforce pointer-typed first arguments.
- `setjmp_record` identifies a saved environment by storing the source `exploded_node`, `superedge`, and original `gcall`.
- `setjmp_svalue` is the symbolic payload written into the target `jmp_buf` region. It exposes analyzer visitor, dump, and widget hooks and can recover the original exploded-node index.
- `stale_jmp_buf` is a `pending_diagnostic` subclass for warning about `longjmp` into a frame that has already returned.
- `region_model::on_setjmp` and `region_model::on_longjmp` are the core state mutators.
- `exploded_node::on_longjmp` constructs the special cross-edge in the exploded graph.
- `rewind_info_t` carries custom edge semantics and path-rendering events for the rewind.

## Control flow
The normal path starts with `on_setjmp`: the model evaluates the `jmp_buf` pointer, dereferences it to a region, stores a fresh `setjmp_svalue` there, and forces the direct return value of `setjmp` to `0`. Later, when the analyzer sees a `longjmp`, `exploded_node::on_longjmp` reads the buffer contents, extracts the saved `setjmp_record`, validates that the target frame is still on the stack by comparing call strings, and aborts with `stale_jmp_buf` if the frame is gone. If valid, it asks `region_model::on_longjmp` to pop stack frames back to the saved depth, compute the synthetic `setjmp` return value from `longjmp`'s second argument, coerce `0` to `1`, add a nonzero constraint otherwise, and wrap the result as unmergeable so first-return and rewind-return paths stay distinct. The exploded graph then gets a custom edge whose path events describe rewinding from the `longjmp` site to the original `setjmp` site.

## Dependencies
- Analyzer graph/path machinery: `exploded_graph`, `exploded_node`, `exploded_edge`, `checker_path`, and `checker_event`.
- `region_model` and `constraint_manager` for memory/state mutation and nonzero constraints.
- GCC GIMPLE call inspection and tree typing helpers.

## Integration points
- The file extends `region_model` directly via `on_setjmp` and `on_longjmp`.
- It extends exploded-graph behavior via `exploded_node::on_longjmp` and `rewind_info_t`.
- Diagnostics are routed through `region_model_context` and later annotated in `diagnostic_manager`.
- The custom edge integrates with checker-path rendering by appending rewind events after any final diagnostic event.

## Risks
- Stack validation is intentionally approximate: it only checks call-string prefix compatibility and explicitly does not detect a frame that returned and was later re-entered.
- The model assumes the `jmp_buf` still contains a valid `setjmp_svalue`; overwritten or aliased buffer contents degrade behavior to no-op rather than a refined diagnostic.
- Rewind semantics depend on frame-pop correctness and on preserving leak detection across the synthetic control-flow edge.

## Test/build signals
- The entire file is guarded by `ENABLE_ANALYZER`.
- Diagnostic options are explicit through `OPT_Wanalyzer_stale_setjmp_buffer`.
- The presence of custom exploded-edge and checker-path logic is a strong signal that analyzer regression tests likely validate both warning emission and path narration for `setjmp`/`longjmp` cases, although no local selftests are embedded here.
