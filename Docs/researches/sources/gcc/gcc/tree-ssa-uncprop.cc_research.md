# Research: sources/gcc/gcc/tree-ssa-uncprop.cc

## Purpose
This file implements the `uncprop` GIMPLE SSA pass, which selectively undoes copy/constant propagation when propagation would otherwise force redundant PHI-resolution copies during out-of-SSA translation. Its strategy is to recover source-equivalent SSA names from control-flow-derived equivalences so successor PHI arguments can coalesce with their PHI results.

## Important APIs/Data Structures
- `struct edge_equivalency { tree rhs; tree lhs; }`: attaches a single edge-local fact meaning traversing the edge implies `lhs = rhs`.
- `associate_equivalences_with_edges()`: scans CFG terminators and stores `edge_equivalency` objects in `edge->aux`.
- `val_ssa_equiv_t`: `hash_map<tree_operand_hash, auto_vec<tree>>` mapping a propagated value to candidate equivalent SSA names.
- `record_equiv()` / `remove_equivalence()`: maintain a stack discipline for currently-live equivalences.
- `uncprop_dom_walker`: dominator walker that installs equivalences on entry to a block and removes them after its dominated subtree is processed.
- `uncprop_into_successor_phis()`: rewrites successor PHI arguments to equivalent SSA names when `gimple_can_coalesce_p()` says the replacement can merge with the PHI result.
- `pass_uncprop`: pass wrapper gated by `flag_tree_dom`.

## Control Flow
The pass starts in `pass_uncprop::execute()`, which first calls `associate_equivalences_with_edges()`. That routine scans each basic block’s terminal statement and records facts from `GIMPLE_COND` and `GIMPLE_SWITCH` edges. It handles boolean compares against `0/1`, equality/inequality tests between SSA names and invariants, and one-value switch destinations; it avoids abnormal PHI participants and signed-zero-unsafe floating cases.

After edge annotation, the pass builds `val_ssa_equiv`, computes dominators, and walks the dominator tree from the entry block with `uncprop_dom_walker`. `before_dom_children()` installs an equivalence from the unique dominating predecessor edge when present, then immediately visits successor PHIs via `uncprop_into_successor_phis()`. That routine temporarily pushes any edge-local fact, scans destination PHIs, and if a PHI argument is an invariant or a non-coalescible name, looks up older equivalent SSA names for the same value. It replaces the argument with the newest equivalent that can coalesce with the PHI result. `after_dom_children()` pops the dominator-scoped equivalence stack. Cleanup frees the hash table and every `edge->aux`.

## Dependencies
- CFG and edge utilities from `tree-cfg.h` and `cfganal.h`.
- Dominator traversal from `domwalk.h`.
- SSA/GIMPLE helpers from `ssa.h`, `gimple.h`, and `gimple-iterator.h`.
- Value folding and boolean reasoning from `fold-const.h`.
- Coalescing predicates from `tree-ssa-coalesce.h`.
- SSA boolean-range query `ssa_name_has_boolean_range()` supplied elsewhere in the SSA subsystem.

## Integration Points
This pass runs while the function is still in GIMPLE SSA form and before SSA destruction. Its output improves later out-of-SSA lowering by preferring PHI operands that are already coalescible with PHI results, reducing inserted edge copies and constant materializations. It also relies on edge `aux` storage being otherwise unused during the pass and on dominator info matching the current CFG.

## Risks
- The pass stores raw heap objects in `edge->aux`; any early exit or conflicting `aux` usage would leak memory or corrupt another pass’s metadata.
- It records only one equivalence per edge, so richer facts from complex predicates are intentionally ignored.
- Correctness depends on conservative exclusions such as abnormal PHI users and signed-zero handling; relaxing those rules would risk miscompilation.
- Because replacements are filtered through `gimple_can_coalesce_p()`, profitability is heuristic and may miss some opportunities.

## Test/Build Signals
The pass advertises `PROP_cfg | PROP_ssa` as required properties and destroys none. It computes dominators internally and returns `0` todo flags. Relevant validation signals are reduced redundant copies after out-of-SSA, stable SSA verification after rewrites, and dump output differences in pipelines that enable `flag_tree_dom`.
