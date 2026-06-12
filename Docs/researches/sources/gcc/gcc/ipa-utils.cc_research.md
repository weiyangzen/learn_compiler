# Research: sources/gcc/gcc/ipa-utils.cc

## Purpose
This file implements reusable IPA support routines for GCC. Its responsibilities cluster into four areas: callgraph ordering and SCC discovery, profile and call-count maintenance, semantic queries about recursion and termination, and CFG analysis for discovering basic blocks that always execute.

## Important APIs/Data Structures
`searchc_env` packages Tarjan traversal state for SCC discovery: a DFS stack, output buffer, `nodes_marked_new` splay tree, numbering counters, and a `reduce` mode switch.

`ipa_dfs_info`, defined in `ipa-utils.h`, is stored in `cgraph_node::aux` during traversal. It carries DFS numbers, low links, SCC identity, stack state, and the `next_cycle` chain used when SCCs are reduced to representative nodes.

`postorder_stack` supports non-recursive reverse-postorder construction over callers and alias references.

The principal exported routines are:

- `ipa_reduced_postorder` and `ipa_free_postorder_info`
- `ipa_get_nodes_in_cycle` and `ipa_edge_within_scc`
- `ipa_reverse_postorder`
- `get_base_var`
- `ipa_merge_profiles`
- `recursive_call_p`
- `stmt_may_terminate_function_p`
- `find_always_executed_bbs`

`scale_ipa_profile_for_fn` is internal but important because `ipa_merge_profiles` uses it as the fallback when CFG-level profiles cannot be merged structurally.

## Control Flow
The SCC logic is a customized Tarjan implementation. `ipa_reduced_postorder` initializes per-node DFS state in `node->aux`, inserts candidate functions into a splay tree keyed by UID, and repeatedly calls `searchc` on still-unvisited nodes. `searchc` follows callee edges, honors an optional `ignore_edge` callback, resolves aliases through `ultimate_alias_target`, and either emits full node order or collapses SCCs into one representative plus a `next_cycle` chain.

`ipa_reverse_postorder` takes the opposite direction: it walks caller edges and alias referrers using an explicit stack so it can output nodes in reverse topological order suitable for streaming or analysis that depends on reverse call dependencies.

`ipa_merge_profiles` is the file's densest control flow. It first rejects cases with missing definitions or unusable counts, then merges function-level execution counts and metadata. For bodies with GIMPLE, it may temporarily duplicate a declaration so LTO body loading can coexist with merged decls, loads both bodies, verifies structural compatibility of CFG blocks and call sites, and then either:

- merges block and edge counts, speculative call edges, and recomputed summaries when the CFGs match, or
- falls back to scaling only IPA edge counts when they do not

`recursive_call_p` resolves aliases and semantic equivalence to decide whether a call is provably recursive even when aliases are involved.

`stmt_may_terminate_function_p` is a local predicate used by path analysis. It short-circuits on externally visible exceptions, volatile asm, trapping statements, and calls with side effects, while exempting pure/const or modref-proven side-effect-free calls.

`find_always_executed_bbs` is a two-phase CFG analysis. First it performs a forward walk from entry, stopping when it encounters blocks or statements that may terminate execution or enter infinite looping regions. Then it performs a backward DFS from exit, augmented with synthetic predecessors for terminating blocks, computing preorder/postorder/low/high values. A block is marked always executed when its subtree cannot be exited except through itself, which is checked by comparing its low/high envelope against its own DFS numbers.

## Dependencies
This file depends on:

- callgraph and symbol-table infrastructure from `cgraph.h`
- LTO decl-state handling from `lto-streamer.h`
- CFG, loop, dominance, and exception queries from `cfganal.h`, `cfgloop.h`, `tree-eh.h`, and related headers
- profile-count arithmetic and function summaries from `ipa-fnsummary.h`, `ipa-cp.h`, and `ipa-prop.h`
- modref summaries from `ipa-modref.h`

It also assumes ownership of `node->aux` during traversal utilities, which is a strong dependency on pass sequencing and cleanup discipline.

## Integration Points
Traversal routines here support IPA passes that need SCC orderings or reverse dependency orderings before transforming the callgraph.

`ipa_merge_profiles` integrates with function versioning, semantic equivalence, LTO body materialization, and summary recomputation. It is the bridge that keeps profile information from being lost when functions are merged or replaced.

`find_always_executed_bbs` and `stmt_may_terminate_function_p` integrate with summary passes such as modref that need "guaranteed execution" information rather than simple reachability.

The polymorphic and profile infrastructure in other IPA files depends on these utilities being phase-correct and on their use of dump hooks and checking assertions.

## Risks
The biggest structural risk is `node->aux` reuse. `ipa_reduced_postorder`, `ipa_reverse_postorder`, and related code all assume exclusive temporary ownership of that field and require `ipa_free_postorder_info` or equivalent cleanup.

`ipa_merge_profiles` is intentionally permissive but complicated. It temporarily breaks decl/body associations during LTO merging, depends on CFG isomorphism tests that are not semantic proofs, and has multiple fallback paths. Small changes to call ordering, speculative edges, or block numbering could invalidate the precise merge path and silently downgrade to count scaling.

`find_always_executed_bbs` encodes a nuanced notion of "always executed" that depends on exception behavior, infinite-loop assumptions, and CFG shape. Callers that pass the wrong `assume_return_or_eh` value can get materially different answers.

## Test/Build Signals
This file contains several strong internal validation signals:

- `gcc_checking_assert` guards around traversal invariants and polymorphic metadata
- detailed `dump_file` logging for profile merges and always-executed block discovery
- reliance on CFG structural comparisons, block indices, and edge order, which tend to surface mismatches quickly in checking builds

There is no standalone test harness in the file. Validation is indirect through IPA, LTO, devirtualization, and CFG-analysis regression tests that exercise these utilities.
