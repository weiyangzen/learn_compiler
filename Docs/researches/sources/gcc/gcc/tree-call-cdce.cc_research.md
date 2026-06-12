# Research: sources/gcc/gcc/tree-call-cdce.cc

## Purpose
`tree-call-cdce.cc` implements GCC's conditional dead call elimination pass for certain errno-setting math builtins. It either shrink-wraps mostly-dead builtin calls behind argument checks that only preserve the error-setting cases, or replaces result-producing builtins with internal functions plus a guarded fallback/or errno-setting path.

## Important APIs/data structures
- `struct inp_domain`: integerized approximation of a builtin's valid argument domain, including lower/upper bound presence and inclusivity.
- Domain helpers:
  - `get_domain`
  - `check_target_format`
  - `get_no_error_domain`
- Candidate filters:
  - `check_pow`
  - `check_builtin_call`
  - `can_test_argument_range`
  - `edom_only_function`
  - `can_guard_call_p`
  - `can_use_internal_fn`
- Condition builders:
  - `comparison_code_if_no_nans`
  - `gen_one_condition`
  - `gen_conditions_for_domain`
  - `gen_conditions_for_pow_cst_base`
  - `gen_conditions_for_pow_int_base`
  - `gen_conditions_for_pow`
  - `gen_shrink_wrap_conditions`
- CFG transformation helpers:
  - `shrink_wrap_one_built_in_call_with_conds`
  - `shrink_wrap_one_built_in_call`
  - `use_internal_fn`
  - `shrink_wrap_conditional_dead_built_in_calls`
- Pass wrapper:
  - `pass_call_cdce`
  - `make_pass_call_cdce`

## Control flow
Candidate selection:
- `pass_call_cdce::gate` runs only when `flag_tree_builtin_call_dce` is enabled.
- `execute` scans each basic block, skipping size-optimized blocks because the transformation always increases code size.
- A call qualifies if it is a normal builtin, structurally guardable, and either:
  - has no used LHS but `can_test_argument_range` says argument checks can conservatively identify error cases, or
  - has a used LHS and `can_use_internal_fn` finds a supported internal-function replacement plus either argument-range testing or NaN-based EDOM-only detection.

Condition synthesis:
- For one-argument builtins, `get_no_error_domain` returns a conservative valid domain and `gen_conditions_for_domain` emits lower/upper bound compare sequences.
- For `pow`, `check_pow` restricts candidates to constant bases in a bounded range or integer-converted bases of 8/16/32 bits, and dedicated generators produce checks on exponent and sometimes base.
- Conditions are emitted so the original call executes when a condition is false, i.e. when errno might need to be set.

Shrink-wrapping transformation:
- `shrink_wrap_one_built_in_call_with_conds` performs the CFG surgery.
- It finds or creates a join block, inserts condition statements, repeatedly splits blocks into a guard chain, creates true/false edges, and optionally moves a replacement internal-function call into a separate fast path block.
- If both original and replacement calls produce a value, a PHI node is created in the join block and all uses of the replacement result are redirected to the PHI.
- Profile counts/probabilities are updated to make call edges `very_unlikely`, and dominator info is repaired when possible.

Internal-function path:
- `use_internal_fn` first inserts the internal call with the original LHS.
- The original builtin either becomes the slow-path guarded call or, in NaN/EDOM-only cases, may be replaced by `IFN_SET_EDOM` if the target supports direct errno assignment.
- If argument-range testing is unavailable but the builtin is EDOM-only, the guard becomes `lhs == lhs` / not-NaN logic, with an exception-safe fallback form when `EQ_EXPR` might trap.

Pass completion:
- After all candidates are transformed, the pass frees post-dominator info, marks virtual operands for renaming, and returns `TODO_update_ssa`.

## Dependencies
- GIMPLE/SSA/CFG manipulation: `gimple.h`, `gimple-iterator.h`, `tree-cfg.h`, `tree-into-ssa.h`, `ssa.h`, `cfghooks.h`.
- Builtin and internal function metadata: `builtins.h`, `internal-fn.h`, `backend.h`, `stor-layout.h`, `fold-const.h`.
- EH and clobber handling: `tree-eh.h`, `tree-dfa.h`.
- Pass/debug infrastructure: `tree-pass.h`, `gimple-pretty-print.h`.

## Integration points
- Relies on builtin classification via `DECL_FUNCTION_CODE` and target floating-point format tables.
- Uses `replacement_internal_fn(call)` and `IFN_SET_EDOM`, so it is tightly coupled to GCC's internal-fn lowering pipeline and target hooks for errno support.
- Leaves SSA and virtual operand cleanup to the standard post-pass machinery through `TODO_update_ssa` and `mark_virtual_operands_for_renaming`.

## Risks
- Domain checks are conservative approximations, not exact IEEE/C99 semantics; they intentionally preserve correctness but may miss optimization opportunities.
- The implementation assumes IEEE-like formats for many hardcoded bounds. Non-IEEE targets are largely filtered out rather than fully supported.
- CFG rewriting is invasive: block splits, edge probability updates, PHI insertion, and EH-sensitive condition generation all have correctness risk if surrounding invariants change.
- The pass only handles a curated builtin subset. Behavior depends on exact builtin codes, target support for internal functions, and whether calls end the basic block.

## Test/build signals
- Pass registration is explicit through `pass_data_call_cdce` and `make_pass_call_cdce`.
- `dump_file` with `TDF_DETAILS` prints discovered candidates and successful shrink-wrap notes including source locations.
- Assertions enforce assumptions such as nonempty generated condition sets, supported `pow` candidate forms, and CFG properties needed for guarded transformation.
- Returning `TODO_update_ssa` and renaming virtual operands are key integration/build signals that downstream SSA verification should remain clean.
