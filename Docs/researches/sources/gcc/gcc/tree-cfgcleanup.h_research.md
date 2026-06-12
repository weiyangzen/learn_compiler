# Research: sources/gcc/gcc/tree-cfgcleanup.h

## Purpose
`tree-cfgcleanup.h` is the narrow public contract for the tree/GIMPLE CFG cleanup implementation. It exposes the cleanup entry point, selected helpers used by other passes, and the bitmap that tracks blocks whose CFG shape or terminating statements changed.

## Important APIs/data structures
- `bitmap cfgcleanup_altered_bbs`: global worklist of blocks affected by cleanup or redirection.
- `cleanup_tree_cfg(unsigned = 0)`: main cleanup driver, optionally followed by SSA update flags.
- `fixup_noreturn_call(gimple *stmt)`: prepares a discovered noreturn call for CFG repair.
- `delete_unreachable_blocks_update_callgraph(cgraph_node *dst_node, bool update_clones)`: removes unreachable CFG blocks while synchronizing callgraph/cgraph clone state.
- `clean_up_loop_closed_phi(function *)`: declared here but implemented elsewhere; part of loop/SSA cleanup surface.
- `phi_alternatives_equal`, `canonicalize_bool_cond`: reusable helpers for PHI and boolean-condition normalization.

## Control flow
This header contains declarations only. Operationally, callers either invoke full CFG cleanup through `cleanup_tree_cfg`, precondition noreturn calls before cleanup with `fixup_noreturn_call`, or request callgraph-aware dead-block deletion. The shared `cfgcleanup_altered_bbs` bitmap lets implementation code iterate only blocks that need repeated control-flow and merge processing.

## Dependencies
- Depends on GCC core middle-end types: `bitmap`, `gimple`, `gcond`, `basic_block`, `edge`, `function`, and `cgraph_node`.
- Couples directly to `tree-cfgcleanup.cc` for implementation and indirectly to CFG, SSA, loop, and callgraph subsystems.

## Integration points
- Used by optimization passes that need to rerun CFG cleanup after transformations.
- `fixup_noreturn_call` is a staging helper for passes that change call semantics and need a later `cleanup_tree_cfg` run.
- `delete_unreachable_blocks_update_callgraph` bridges GIMPLE CFG pruning with `cgraph` bookkeeping, including inline clones.

## Risks
- The shared global bitmap implies hidden state; callers must respect the implementation’s lifecycle rather than treating it as a persistent API object.
- `cleanup_tree_cfg` interacts with SSA, dominators, loop metadata, and EH edges; invoking it at the wrong point can force extra repair work or expose invalid intermediate state.
- Callgraph-aware deletion is higher risk than raw CFG pruning because stale edge/clone references can survive if statements are not fully synchronized.

## Test/build signals
- Build health is signaled by successful linkage against `tree-cfgcleanup.cc`.
- Runtime validation is primarily through downstream CFG/SSA verifiers and passes that depend on consistent dominators, loop state, and callgraph edges after cleanup.
