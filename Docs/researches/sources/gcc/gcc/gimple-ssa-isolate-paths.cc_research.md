# Research: sources/gcc/gcc/gimple-ssa-isolate-paths.cc

## Purpose
`gimple-ssa-isolate-paths.cc` implements the pass that detects CFG paths leading to statically identifiable erroneous or undefined behavior and isolates them. It can duplicate blocks for path-specific UB, replace offending operations with `__builtin_trap`, warn about null dereferences and returning addresses of locals, and clean up CFG/SSA afterward.

## Important APIs/Data Structures
The file revolves around several helper families:
- Trap insertion and path isolation: `insert_trap`, `isolate_path`.
- UB detection for values known to be zero or null: `is_divmod_with_given_divisor`, `stmt_uses_name_in_undefined_way`, `stmt_uses_0_or_null_in_undefined_way`.
- Return-local diagnostics: `args_loc_t`, `locmap_t`, `diag_returned_locals`, `is_addr_local`, `handle_return_addr_local_phi_arg`, `warn_return_addr_local`.
- Scans: `find_implicit_erroneous_behavior`, `find_explicit_erroneous_behavior`.
- Pass entry: `gimple_ssa_isolate_erroneous_paths`.

Global-ish locals `cfg_altered` and `bb_split_points` track whether the CFG changed and which statements require delayed block splitting when post-dominance information is live.

`args_loc_t` is the main diagnostic data structure. It records the number of return-expression operands inspected plus the source locations of local variables or `alloca`-like calls whose addresses flow to a return statement. The `nargs` versus `locvec.length()` comparison determines whether a diagnostic should say "returns" or "may return".

## Control Flow
`gimple_ssa_isolate_erroneous_paths` is the top-level pipeline:
1. Initialize original/copy tables used during block duplication.
2. Clear `cfg_altered`.
3. Run `find_implicit_erroneous_behavior` first, because block duplication creates new SSA names and should complete before edge-removing transformations.
4. Run `find_explicit_erroneous_behavior` for direct null/zero UB and direct return-of-local cases.
5. Free original/copy tables.
6. If CFG changed, drop dominator info, mark loops for fixup, and request CFG cleanup plus SSA update.

`find_implicit_erroneous_behavior` scans PHIs in each block, skipping blocks with abnormal/EH outgoing edges or self-edges. It handles two patterns:
- PHI arguments equal to zero/null that feed uses in the same block proven erroneous by `stmt_uses_name_in_undefined_way`; each triggering edge is isolated with `isolate_path`.
- PHI arguments that may carry addresses of local variables into return statements; `handle_return_addr_local_phi_arg` records diagnostics and optionally isolates the returning path by redirecting it to a duplicated block whose return value becomes zero.

`isolate_path` duplicates the basic block if needed, redirects the chosen incoming edge to the duplicate, finds the counterpart of the offending statement in the duplicate, and either inserts a trap or rewrites the duplicated return to zero. Outgoing edges from a trapping duplicate are removed to avoid unnecessary PHI repair and to expose later DCE.

`find_explicit_erroneous_behavior` scans statements directly. It inserts traps for explicit null dereferences or division/modulo by zero when those are represented literally in GIMPLE, and separately warns or rewrites return statements that directly return the address of a local variable.

## Dependencies
The pass depends on CFG mutation hooks (`duplicate_block`, `redirect_edge_and_branch`, `split_block`, `remove_edge`), dominator/post-dominator queries, SSA and immediate-use traversal, null/dereference inference helpers (`infer_nonnull_range_by_dereference`, `infer_nonnull_range_by_attribute`), diagnostics, builtins, and loop-fixup infrastructure.

## Integration Points
This is a standalone GIMPLE pass exported by `make_pass_isolate_erroneous_paths`. Its gate enables it when path-isolation flags or null-dereference warnings are active. It interacts strongly with SSA update and CFG cleanup infrastructure by returning `TODO_cleanup_cfg | TODO_update_ssa` when it has transformed the graph.

It also integrates diagnostics and optimization: the same scan can emit warnings, isolate a UB path for later simplification, or rewrite definite bad returns to zero depending on the user flags.

## Risks
CFG surgery is the dominant risk. The file is careful to avoid blocks with abnormal outgoing edges, self-edges during PHI processing, and certain post-dominator interactions that require delayed splitting. A mistake here would corrupt PHIs or leave dangling SSA references after edge removal. The pass is also intentionally conservative in some cases, such as refusing to treat potential divide-by-zero as isolatable when non-call exceptions may be enabled. Return-local analysis is recursive across assignments, builtins, and PHIs, so missed cases reduce diagnostics while mistaken positives could rewrite valid code.

## Test/Build Signals
The file emits warnings for null dereferences and returning local addresses, and returns explicit TODO flags when CFG/SSA repair is required. Those diagnostics and cleanup requests are the main observable runtime signals from this pass. There are no local selftests in the source.
