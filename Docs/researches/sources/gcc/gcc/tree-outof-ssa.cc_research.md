# Research: sources/gcc/gcc/tree-outof-ssa.cc

## Purpose
`tree-outof-ssa.cc` converts GCC GIMPLE from SSA form back into normal form in preparation for RTL expansion. It coalesces SSA names into partitions, optionally performs temporary-expression replacement (TER), inserts copies to eliminate PHIs, removes obsolete clobbers, and leaves enough partition metadata for later expansion to map non-SSA variables onto RTL storage.

## Important APIs/Data Structures
- `ssa_is_replaceable_p(gimple *)`: exported TER predicate that decides whether a statement's defining expression can be forwarded safely.
- `ssaexpand`: declared in the companion header, filled here with partition map, TER bitmap, partition-to-RTL mappings, and partition bitmaps for parameter default defs and undefined values.
- `elim_graph`: compact per-edge graph used during PHI elimination. It stores participating partitions, copy edges, source locations, visited state, and queued constant copies.
- Edge-copy helpers `insert_partition_copy_on_edge`, `insert_value_copy_on_edge`, `insert_rtx_to_part_on_edge`, and `insert_part_to_rtx_on_edge`: emit RTL sequences for PHI-resolution copies.
- `expand_phi_nodes`: exported phase that eliminates PHIs across all blocks once partitions are prepared.
- `remove_ssa_form`: internal phase that creates default defs, builds the partition map, coalesces names, applies TER, rewrites trees, and stores summary information in `ssaexpand`.
- `insert_backedge_copies`: pre-pass that rewrites some loop backedge PHI conflicts into ordinary copies before edge splitting becomes necessary.
- `eliminate_useless_phis`: removes dead or virtual PHIs before the main out-of-SSA conversion.
- `finish_out_of_ssa`: exported cleanup for all partition and bitmap state.
- `rewrite_out_of_ssa`: exported high-level driver.

## Control Flow
`rewrite_out_of_ssa` starts by deleting indirect clobbers that only constrain lifetimes. It then calls `insert_backedge_copies` to handle critical loop-backedge conflicts in GIMPLE, reducing later edge-splitting cost. Next it removes useless PHIs and finally calls `remove_ssa_form`.

`remove_ssa_form` creates default defs for parameters, initializes a `var_map`, coalesces SSA names into partitions, normalizes the partition view, optionally computes replaceable expressions for TER, rewrites tree uses to partition representatives, and records partition bitmaps for special cases such as parameter default defs and undefined-value partitions.

Once partition storage exists, `expand_phi_nodes` walks all basic blocks with PHIs. For each predecessor edge it builds an `elim_graph` from the PHI result partitions and incoming argument partitions. The elimination algorithm then:
1. Builds copy dependencies for the edge.
2. DFS-orders the graph (`elim_forward`).
3. Processes nodes in reverse order, emitting direct copies or creating a temporary RTL register to break cycles (`elim_create`).
4. Emits queued constant or invariant copies after partition-to-partition copies.

EH edges get extra handling: if inserted RTL exists on an EH edge whose successor has multiple predecessors, the edge is split early because RTL land cannot later redirect EH edges safely.

## Dependencies
- SSA and tree infrastructure: `ssa.h`, `tree-ssa.h`, `tree-dfa.h`, `tree-cfg.h`, `gimple.h`, `gimple-iterator.h`.
- Out-of-SSA support and coalescing: `tree-ssa-ter.h`, `tree-ssa-coalesce.h`, `tree-ssa-live.h`, `tree-outof-ssa.h`.
- RTL expansion and CFG/edge manipulation: `rtl.h`, `emit-rtl.h`, `cfghooks.h`, `cfgrtl.h`, `cfganal.h`, `expr.h`, `explow.h`, `dojump.h`.
- Diagnostics and dumps: `gimple-pretty-print.h`, `diagnostic-core.h`, `dumpfile.h`.
- Exception and memory-model support: `tree-eh.h`, `memmodel.h`, `internal-fn.h`, `gimple-fold.h`.

## Integration Points
- This file is the bridge from SSA-based tree optimization to RTL expansion; later `cfgexpand`-style code depends on `ssaexpand` state and partition mappings produced here.
- TER integration means upstream scalar optimizations can influence out-of-SSA behavior by shaping which expressions are replaceable.
- PHI elimination emits RTL on CFG edges, so backend edge splitting and EH constraints directly affect correctness.
- `get_parm_default_def_partitions` and `get_undefined_value_partitions` feed later expansion logic that must distinguish partitions needing special initialization semantics.

## Risks
- The correctness of out-of-SSA hinges on copy placement and cycle breaking. Small errors in elimination order or conflict detection can silently miscompile loops or multi-predecessor joins.
- The file mixes tree-level reasoning with RTL emission, and even contains a comment noting that some expansion logic really belongs elsewhere; this increases maintenance risk.
- EH edges are a major corner case because they cannot be redirected later in RTL form.
- TER is profitable but delicate: forwarding a statement that can throw, has side effects, or has volatile behavior would be unsound.

## Test/Build Signals
- `TDF_DETAILS` dumps show coalescing results, replaceable expressions, inserted edge copies, and CFG state before/after PHI elimination; these are the best diagnostics for this file.
- Useful regression tests include copy cycles in PHIs, critical backedges, EH predecessors, BLKmode aggregate copies, undefined/default-def partitions, and TER-positive vs TER-negative statements.
- Build-time failures often surface later, during RTL expansion or SSA verifier transitions, so successful bootstrap and compare-debug style runs are strong signals for this code.
