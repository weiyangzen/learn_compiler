# Research: sources/gcc/gcc/lcm.cc

## Purpose
`lcm.cc` implements GCC's generic lazy code motion engine over bitmaps and CFG edge lists. It supports partial redundancy elimination and related dataflow optimizations by computing availability, anticipatability, earliest/latest placement, and reverse-LCM placement. The code is written as reusable infrastructure for passes that can be modeled as edge-placement problems.

## Important APIs and Data Structures
- Public entrypoints exported via `lcm.h`:
  - `compute_antinout_edge`
  - `compute_earliest`
  - `compute_available`
  - `pre_edge_lcm_avs`
  - `pre_edge_lcm`
  - `pre_edge_rev_lcm`
- Internal helpers:
  - `compute_laterin`, `compute_insert_delete`
  - `compute_farthest`, `compute_nearerout`, `compute_rev_insert_delete`
- Core data structures:
  - `sbitmap *`: bit vectors indexed by block or edge and expression number.
  - `edge_list *`: dense indexable view of CFG edges.
  - GCC CFG objects such as `basic_block`, `edge`, and `edge_iterator`.
- Each analysis uses worklists plus optimistic initialization to solve forward or backward dataflow problems to a maximal fixed point.

## Control Flow
For normal edge-based LCM, clients call `pre_edge_lcm_avs` or the wrapper `pre_edge_lcm`. The routine builds an `edge_list`, computes global availability with `compute_available`, computes global anticipatability with `compute_antinout_edge`, derives `earliest` placements with `compute_earliest`, then computes `later`/`laterin` using `compute_laterin`. Finally `compute_insert_delete` produces edge insertion bitmaps and block deletion bitmaps.

`compute_available` is a forward worklist solver: initialize `avout` optimistically to all ones, seed blocks in reverse postorder, derive `avin` from predecessor intersections, then propagate changed `avout` values to successors. `compute_antinout_edge` mirrors this backward for anticipatability, using inverted reverse postorder, successor intersections for `antout`, and predecessor requeueing when `antin` changes.

Reverse LCM follows the dual formulation. `pre_edge_rev_lcm` computes anticipatability and availability for the reverse problem, derives `farthest` insertion candidates, solves `nearer`/`nearerout`, and then computes reverse insertion/deletion maps. This is used by optimizations that want to push computations as far as possible rather than as early as possible.

## Dependencies
- CFG analysis support from `cfganal.h`.
- Bitmap APIs, edge-list creation, and block traversal utilities provided indirectly through GCC core headers.
- Global function state via `cfun`, `ENTRY_BLOCK_PTR_FOR_FN`, `EXIT_BLOCK_PTR_FOR_FN`, and `last_basic_block_for_fn`.

## Integration Points
- The file is a reusable engine rather than a pass itself; clients prepare local properties such as `transp`, `avloc`, `antloc`, and `kill`, then consume insertion/deletion maps to rewrite their own IR.
- Debug dumping is available under `LCM_DEBUG_INFO` and writes to GCC's `dump_file`, which is useful for passes integrating this engine.
- Results are keyed by edge indices from `edge_list`, so client code must keep the returned edge list synchronized with its interpretation of insertions.

## Risks
- The algorithms rely on optimistic initialization and careful boundary handling for entry/exit blocks. Off-by-one errors around the extra `laterin`/`nearerout` slots would silently corrupt placement results.
- The code temporarily stores edge indices and queue-membership state in `aux` fields of blocks and edges. Clients must not assume those fields survive or remain untouched during LCM computation.
- Memory management is manual (`XNEWVEC`, `sbitmap_vector_alloc`, explicit frees), so integration bugs can surface as leaks or use-after-free if callers mishandle the returned structures.
- Because the engine is generic, misuse of the local property bitmaps by clients will produce wrong optimization decisions even if `lcm.cc` itself is correct.

## Test/Build Signals
- `LCM_DEBUG_INFO` blocks print edge lists and every intermediate bitmap (`transp`, `avloc`, `antin`, `earliest`, `later`, `insert`, `del`, etc.), which is the primary debugging signal for correctness.
- The code uses deterministic worklist algorithms over CFG orderings, so stable dump diffs are useful regression signals.
- Build-time integration is straightforward, but runtime confidence depends on passes that consume the insertion/deletion maps and on tests that stress loops, entry/exit edges, and irreducible-looking CFG shapes.
