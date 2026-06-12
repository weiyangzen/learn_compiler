# Research: sources/gcc/gcc/tree-assume.cc

## Purpose
`tree-assume.cc` implements GCC's pass for C++23 `[[assume]]` support via synthesized helper functions. It analyzes an assume-function's return path, infers which parameter ranges make the function return true, and writes those ranges back as global range info so later range consumers can treat calls to the assume builtin as constraints on the caller's SSA names.

## Important APIs/data structures
- `class assume_query`
  - `ssa_lazy_cache m_path`: path-local inferred operand ranges while walking a true-return path.
  - `ssa_lazy_cache m_parms`: cumulative union of inferred parameter ranges across successful paths.
  - `bitmap m_parm_list`: parameter SSA versions of interest.
  - `function *m_func`: function under analysis.
- Core methods:
  - constructor `assume_query(function *f, bitmap p)`
  - `process_stmts`
  - `update_parms`
  - `calculate_stmt`
  - `calculate_op`
  - `calculate_phi`
- Pass wrapper:
  - `pass_assumptions`
  - `make_pass_assumptions`

## Control flow
Entry and gating:
- `pass_assumptions::gate` runs only for `fun->assume_function`.
- `execute` builds a bitmap of default-def parameter SSA names whose types support value ranges, enables ranger, constructs `assume_query`, disables ranger, and discards the assume helper function afterward.

Assume analysis:
- The `assume_query` constructor is the main algorithm.
- It first requires a very simple shape: exit block with a single predecessor, a final nondebug `greturn`, and a return value that is a supported symbolic SSA name.
- It only reasons about return value `1` by creating `[1,1]` in the return type's precision.
- The defining statement for the return SSA name must be in the same basic block as the return. Otherwise the query bails out as too much control flow.

Path decomposition:
- If the return SSA is defined by a PHI, `calculate_phi` examines each incoming edge.
- For each PHI arm, it intersects the arm's edge range with the desired return-true range.
- Constant arms or SSA arms whose edge ranges cannot produce the desired value are ignored.
- If an SSA arm is defined in the predecessor block itself, `process_stmts` recursively reasons backward through its defining statement; otherwise the pass conservatively falls back to ranger edge queries for parameters.

Statement/operand reasoning:
- `calculate_stmt` builds a `gimple_range_op_handler` for the statement, then visits operand SSA names.
- `calculate_op` asks GORI/ranger to compute which operand range could yield the desired LHS range at the current statement.
- Non-varying operand results are merged into `m_path`; if the operand is defined in the same block, recursion continues backward through that defining statement.

Parameter export:
- `update_parms` is called after each processed path segment.
- For each tracked parameter, it prefers a path-computed range from `m_path`, falls back to ranger's value at the current source edge/statement, else uses varying.
- The result is unioned with any previously accumulated parameter range in `m_parms`.
- After analysis, non-varying accumulated ranges are written to SSA names via `set_range_info`.

## Dependencies
- Range infrastructure is central: `gimple-range.h`, `gimple-range` query interfaces, GORI, `value_range`, `irange`, `fur_source`, `fur_edge`, `fur_depend`.
- SSA/CFG support: `ssa.h`, `tree-dfa.h`, `tree-cfg.h`, `cfg.h`, `basic-block.h`, `gimple-iterator.h`.
- Pass plumbing: `tree-pass.h`, `function.h`, `options.h`.
- Optional diagnostics use `gimple-pretty-print.h` and CFG dumping.

## Integration points
- The file's header comment explicitly ties it to `gimple-range-infer.cc::gimple_infer_range::check_assume_func()`, which later consumes the global ranges set here.
- Front ends synthesize small assume functions rather than directly encoding assumptions in user functions; this pass interprets that contract.
- Ranger must be enabled around the analysis; the pass therefore integrates tightly with the range-query subsystem rather than generic dataflow.

## Risks
- The algorithm is intentionally narrow. It bails on multiple exit predecessors, unsupported return types, return definitions outside the final block, and more complex control flow.
- It only reasons about return value `1`; alternative boolean encodings or noncanonical optimized forms could reduce effectiveness.
- Parameter ranges are unioned across all successful paths, which is conservative but can dilute precision.
- Same-block recursive backtracking avoids real control-flow reasoning; anything crossing blocks depends on ranger snapshots, so subtle CFG shapes may yield only varying ranges.

## Test/build signals
- Pass registration is explicit through `pass_data_assumptions` and `make_pass_assumptions`.
- `dump_file` plus `TDF_DETAILS` prints parameter merges, PHI-edge decisions, path-computed ranges, and a final CFG dump, which is the main debugging signal.
- `TODO_discard_function` is returned after execution, signaling that assume helper functions are analysis artifacts rather than codegen targets.
