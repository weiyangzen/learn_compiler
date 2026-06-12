# Research: sources/gcc/gcc/tree-tailcall.cc

## Purpose
`tree-tailcall.cc` performs GIMPLE-level tail-call analysis and optimization. It serves two related goals:
- eliminate eligible self-recursive tail calls by turning them into loops
- mark eligible non-recursive tail calls for later sibling-call optimization at RTL

It also implements limited accumulator-based tail-recursion elimination for return expressions like `a + m * f(...)`, and it enforces/diagnoses `musttail` constraints when those calls are present.

## Important APIs/Data Structures
- `struct tailcall`: per-candidate record containing the call iterator, whether it is tail recursion, sanitizer-exit bookkeeping, affine return-shape data (`mult`, `add`), and linked-list chaining.
- Global accumulator state:
  - `m_acc`
  - `a_acc`
  - `tailr_arg_needs_copy`
- Discovery/analysis helpers:
  - `suitable_for_tail_opt_p`
  - `suitable_for_tail_call_opt_p`
  - `single_non_eh_succ_edge`
  - `independent_of_stmt_p`
  - `process_assignment`
  - `propagate_through_phis`
  - `empty_eh_cleanup`
  - `find_tail_calls`
- Transformation helpers:
  - `eliminate_tail_call`
  - `optimize_tail_call`
  - `create_tailcall_accumulator`
  - `adjust_accumulator_values`
  - `adjust_return_value`
- Main driver:
  - `tree_optimize_tail_calls_1`
- Pass wrappers:
  - `pass_tail_recursion`
  - `pass_tail_calls`
  - `pass_musttail`

## Control Flow
- `tree_optimize_tail_calls_1` is the central driver. It walks normal exits and selected `musttail` noreturn cases, calls `find_tail_calls`, then decides whether to build PHIs/accumulators and apply transformations.
- `find_tail_calls` performs backward scanning from returns toward predecessor chains:
  - ignores debug/nop/clobber noise
  - rejects memory/volatile work after the call
  - tracks sanitizer cleanup patterns for `musttail`
  - verifies call-site legality: stdarg/alloca/setjmp/sjlj/eh-return restrictions, local-variable escape, result object aliasing, EH cleanup behavior, and address-taken argument hazards
  - detects self recursion when callee and arguments match the current function closely enough
  - analyzes post-call assignments with `process_assignment` to recognize simple return forwarding or affine forms suitable for accumulator-based elimination
- If recursive candidates require it, `tree_optimize_tail_calls_1` constructs entry PHIs for copied parameters and optional `a_acc`/`m_acc` accumulators.
- `optimize_tail_call` either:
  - invokes `eliminate_tail_call` for self recursion, which rewrites the call into a jump to the entry block, patches argument PHIs/copies, updates accumulators, profile counts, and loop metadata
  - or marks a non-recursive call with `gimple_call_set_tail` for later sibcall optimization
- If accumulator-based elimination occurred, all remaining returns are rewritten with `adjust_return_value` so they compute `a_acc + m_acc * retval`.
- Pass wrappers select policy:
  - `pass_tail_recursion`: only loopify recursion
  - `pass_tail_calls`: also mark sibling-call candidates
  - `pass_musttail`: fallback pass used specifically to honor `musttail` when the normal tail-call pass did not run

## Dependencies
- Depends deeply on CFG, SSA, EH, and loop infrastructure: `tree-cfg.h`, `tree-into-ssa.h`, `tree-dfa.h`, `tree-eh.h`, `cfgloop.h`, `tree-ssa-live.h`.
- Uses IPA and callgraph information: `cgraph.h`, `ipa-utils.h`, `ipa-cp.h`, `ipa-prop.h`, `symbol-summary.h`.
- Integrates sanitizer-specific logic via `asan.h` and explicit handling of `BUILT_IN_TSAN_FUNC_EXIT`.
- Uses target/common option state and diagnostics: `common/common-target.h`, `diagnostic-core.h`, `intl.h`.

## Integration Points
- Registered as three GIMPLE passes with different gates and policies: `tailr`, `tailc`, and `musttail`.
- Feeds later stages in two ways:
  - by structurally rewriting recursion into loops before later CFG/SSA consumers
  - by setting the tail-call flag on calls for RTL sibcall handling
- Interacts with SSA renaming and CFG cleanup through returned `TODO_cleanup_cfg | TODO_update_ssa_only_virtuals` when changes occur.
- Consults sanitizer instrumentation, EH structure, and liveness data so tail-call legality matches the transformed function's runtime obligations.

## Risks
- This file is correctness-sensitive because it removes calls or changes their lifetime/stack behavior. Missed aliasing, EH, or sanitizer constraints can cause silent miscompilation.
- `musttail` handling is intentionally strict and includes special-case diagnostics. Any gap between these checks and backend reality either rejects valid code or accepts code the backend cannot honor.
- Accumulator-based elimination assumes associative math for floating point and rejects fixed-point returns. If those guards are weakened incorrectly, transformed results can change numerically.
- The backward walk across CFG edges, PHIs, and cleanups is complex. Bugs in `find_tail_calls` can misclassify non-tail code as tail or fail to preserve edge-local semantics.
- Tail recursion elimination mutates profiles, loops, PHIs, and parameter copies simultaneously. Structural inconsistencies can surface later during SSA or loop verification.

## Test/Build Signals
- Pass gating and names (`tailr`, `tailc`, `musttail`) make this file visible in GCC pass dumps and scheduling.
- Detailed `dump_file` traces report rejected causes and successful eliminations/markings, which is essential for debugging legality decisions.
- The code uses many targeted diagnostics and warnings for `musttail`, including local-address escape warnings and explicit failure reasons.
- Internal validation relies on `gcc_assert` plus downstream CFG/SSA verification; practical coverage comes from recursion, sibcall, sanitizer, EH, and `musttail` regression suites rather than isolated unit tests.
