# Research: sources/gcc/gcc/ccmp.cc

## Purpose
`ccmp.cc` expands boolean-and or boolean-or comparison trees into target conditional-compare instruction sequences when the target supports them. Its role is to recognize profitable candidate expressions in a single basic block, lower them through target hooks into CC-register-producing RTL, and then finish with a conditional-store instruction that yields the requested scalar boolean result.

## Important APIs/Data Structures
The file exposes `expand_ccmp_expr` as its main entry point and `get_compare_parts` as a helper for decomposing SSA booleans into compare operands and `rtx_code` conditions.

Internally, the main helpers are:

- `ccmp_tree_comparison_p`, which decides whether a tree operand is either a plain boolean or an SSA name defined by a comparison in the same basic block.
- `ccmp_candidate_p`, which recursively validates a `BIT_AND_EXPR` or `BIT_IOR_EXPR` tree as a legal CCMP candidate.
- `expand_ccmp_next`, which asks `targetm.gen_ccmp_next` to append another compare or ccmp step.
- `expand_ccmp_expr_1`, which recursively builds the compare chain and chooses operand ordering based on success and estimated sequence cost.

The effective data structures are gimple SSA names, basic blocks, temporary RTL compare expressions, and two deferred instruction sequences: `prep_seq` for operand preparation and `gen_seq` for compare generation.

## Control Flow
The file implements a clearly staged algorithm.

First, `expand_ccmp_expr` rejects anything that is not an outermost `BIT_AND_EXPR` or `BIT_IOR_EXPR` tree reducible to same-block comparisons through `ccmp_candidate_p`.

Second, `expand_ccmp_expr_1` recursively walks the boolean tree. If both operands are simple comparisons, it tries both execution orders. It calls `targetm.gen_ccmp_first` to emit the first compare in each order, then `expand_ccmp_next` to append the second comparison under the controlling logical operator. It computes sequence cost using `seq_cost` and chooses the cheaper successful order.

If only one side is a direct comparison and the other is another candidate boolean tree, the function recursively expands the nested side first and then appends the direct comparison. The algorithm explicitly avoids the case where both sides are independently nested candidates because the CC register cannot represent both sides simultaneously.

Third, once a temporary CC-register comparison expression is produced, `expand_ccmp_expr` finds a `cstore_optab` pattern for the selected CC mode and emits `prep_seq`, then `gen_seq`, then a final `emit_cstore` to convert the CC result into the requested scalar mode.

If any step fails, the function deletes all emitted insns back to the pre-entry marker with `delete_insns_since` and returns `NULL_RTX`.

## Dependencies
This file depends on gimple SSA form, basic-block identity, tree-to-RTL condition-code translation, optabs, and target hooks. The target must provide `gen_ccmp_first`, `gen_ccmp_next`, and a usable `cstore` pattern for the selected `CCmode` or specialized `SELECT_CC_MODE`.

It also depends on profile-sensitive costing via `optimize_insn_for_speed_p` and `seq_cost`, which means instruction selection is not purely structural.

## Integration Points
`ccmp.cc` sits in the lowering path between gimple boolean SSA expressions and emitted RTL. Passes that call `expand_ccmp_expr` are asking for a target-specific optimization rather than generic boolean lowering.

Its output integrates directly with later RTL passes because it emits standard RTL sequences and uses normal compare and conditional-store machinery. Its candidate checks also tie it closely to SSA liveness and block-local structure produced earlier in the pipeline.

## Risks
The file is highly sensitive to target hook coverage. A target may support integer conditional compare but not floating-point forms, and the code explicitly documents that operand order can determine success. This makes target incompleteness a semantic risk rather than just a missed optimization.

Compile-time risk also appears in recursion and re-expansion. The file contains a PR69619 workaround that avoids excessive duplicate expansion when sequence cost becomes large, indicating this logic can otherwise blow up compile time on complex boolean trees.

Correctness depends on same-basic-block and single-use assumptions. If those preconditions are weakened elsewhere, CC register lifetimes or value equivalence can break.

## Test/Build Signals
The file uses `gcc_assert` to enforce structural invariants such as allowed logical operators and recursive shape assumptions. Failure to find `cstore_optab` or target CCMP hooks simply causes a clean `NULL_RTX` fallback, so missing target support is expected behavior rather than a crash.

Useful validation signals are target-specific code-generation tests that compare emitted RTL or assembly for chained boolean comparisons, mixed integer and floating-point cases, operand-ordering edge cases, and regressions around compile-time explosion for nested boolean trees.
