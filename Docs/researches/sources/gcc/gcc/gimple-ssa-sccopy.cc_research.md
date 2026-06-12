# Research: sources/gcc/gcc/gimple-ssa-sccopy.cc

## Purpose

This file implements GCC's strongly connected copy propagation pass, named `sccopy`. It removes trivial copy assignments and redundant PHI cycles by discovering strongly connected components in the SSA dataflow graph and replacing an SCC with the single outside value it ultimately copies.

## Important APIs and Data Structures

- `stmt_may_generate_copy(gimple *)`: gatekeeper that decides whether a statement participates in the pass. It accepts PHIs and single-RHS assignments that behave like copies or constant moves.
- `get_all_stmt_may_generate_copy()`: collects all candidate statements from every basic block and PHI list in `cfun`.
- `enum vstate` and `struct vertex`: per-SSA-name Tarjan state tracking `active`, `state`, `index`, and `lowlink`.
- `class scc_discovery`: non-recursive Tarjan SCC implementation over a restricted subgraph of candidate statements. Key members are `vertices`, `worklist`, `stack`, and `compute_sccs(...)`.
- `class scc_copy_prop`: orchestration class for propagation. It owns `dead_stmts`, provides `visit_op(...)` to classify operands as inside or outside the current SCC, `replace_scc_by_value(...)` to rewrite uses, and `propagate()` as the main algorithm.
- `pass_data_sccopy` and `pass_sccopy`: GCC pass registration objects. The pass requires CFG and SSA properties and returns `TODO_cleanup_cfg` when it changes the function.

## Control Flow

- The pass entry point is `pass_sccopy::execute(...)`, which creates an `scc_copy_prop` instance and runs `propagate()`.
- `propagate()` gathers all candidate statements, computes SCCs once over that candidate graph, and stores them in reverse topological order.
- For each SCC, it first prunes statements whose basic blocks disappeared due to earlier CFG changes, which matters because replacing uses can remove EH edges and blocks.
- It then builds two sets:
- `outer_ops`: operands used by statements in the SCC that originate outside the SCC.
- `inner`: statements whose RHS operands stay entirely within the SCC.
- If `outer_ops` has exactly one value, the SCC is redundant and `replace_scc_by_value(...)` rewrites every SCC result SSA name to that value and marks the definitions dead.
- If `outer_ops` has multiple values, the pass recomputes SCCs on the `inner` subset and pushes those onto the worklist, implementing the paper's recursive step without actual recursion.
- Cleanup happens in `scc_copy_prop::~scc_copy_prop()`, which runs `simple_dce_from_worklist(dead_stmts)` and then purges dead EH edges from all blocks.

## Dependencies

- Uses GCC SSA/GIMPLE infrastructure heavily: PHIs, assignments, SSA name versioning, defining statements, immediate uses, and CFG iteration.
- Relies on `replace_uses_by(...)` for rewrites and `simple_dce_from_worklist(...)` for removing now-dead definitions.
- Depends on tree metadata such as `SSA_NAME_PTR_INFO` and `SSA_NAME_RANGE_INFO` to conservatively reject copy propagation when it would lose alignment or range facts.
- Integrates with GCC pass machinery via `gimple_opt_pass`, `pass_data`, and `TODO_cleanup_cfg`.

## Integration Points

- This pass is a standalone GIMPLE optimization pass created by `make_pass_sccopy(...)`.
- It runs after SSA has been built and expects valid CFG and SSA properties.
- By eliminating redundant PHIs and copies before later optimizations, it can simplify the IR consumed by DCE, CFG cleanup, and later scalar passes.
- Its dump output uses `dump_file` and `TDF_DETAILS`, including per-replacement traces and SCC sizes.

## Risks

- Precision is intentionally conservative. The pass refuses copies that would drop pointer info or non-pointer range info, so behavior depends on metadata consistency elsewhere in SSA maintenance.
- The SCC logic assumes every candidate statement defines a single SSA name that can index `vertices` by `SSA_NAME_VERSION`; malformed inputs would violate that invariant.
- CFG mutation during propagation is handled by pruning dead statements from SCCs, but this makes the pass sensitive to subtle interactions with EH edge removal and later cleanup.
- Only a narrow class of copy-like assignments is recognized. If future GIMPLE forms encode equivalent copies differently, this pass will miss them until explicitly taught.

## Test/Build Signals

- The pass advertises itself as `"sccopy"` and can be observed through GCC pass dumps when `dump_file` is enabled.
- `TDF_DETAILS` dumps show each SSA replacement and the size of each eliminated SCC, which is the most direct behavioral signal.
- A nonzero return from `execute(...)` becomes `TODO_cleanup_cfg`, so downstream CFG cleanup activity is a secondary signal that propagation changed the IR.
