# Research: sources/gcc/gcc/tree-ssa-live.h

## Purpose
This header declares the public interface for SSA-tree liveness support implemented in `tree-ssa-live.cc`. It exposes the partition-based variable map used by out-of-SSA and liveness code, the `tree_live_info_d` structure for partition live-in/live-out bitmaps, helpers for querying those structures, a lighter-weight automatic-variable liveness API, and a small on-demand virtual operand liveness class.

## Important APIs/Data Structures
- `struct _var_map` / `var_map`:
  holds the partition manager (`partition var_partition`), optional view remapping arrays (`partition_to_view`, `view_to_partition`), partition counts, base-variable index mapping, region description (`bmp_bbs`, `vec_bbs`), an optional `bitint` filter bitmap, and `outofssa_p` mode flag.
- Partition/query APIs:
  `init_var_map`, `delete_var_map`, `var_union`, `partition_view_normal`, `partition_view_bitmap`, `num_var_partitions`, `partition_to_var`, `version_to_var`, `var_to_partition`, `var_to_partition_to_var`, `basevar_index`, and `num_basevars`.
- Region helper:
  `region_contains_p` centralizes whether a `basic_block` is within the map’s analysis region, with special handling for whole-function/out-of-SSA/bitint modes.
- `struct tree_live_info_d` / `tree_live_info_p`:
  binds a `var_map` to `livein` and `liveout` bitmap arrays, block count, work stack, and bitmap obstacks.
- Liveness APIs:
  `delete_tree_live_info`, `calculate_live_ranges`, `live_on_entry`, `live_on_exit`, `live_var_map`, and `make_live_on_entry`.
- Stack-variable liveness APIs:
  `live_vars_map`, `compute_live_vars`, `live_vars_at_stmt`, and `destroy_live_vars`.
- `virtual_operand_live`:
  a small class with `get_live_in`, `get_live_out`, and `get_live_on_edge` methods backed by lazily initialized cached `liveout` state.

## Control Flow
As a header, this file mostly defines data layout and inline accessors rather than full algorithms. The effective control flow exposed here is:
- create a `var_map` for a function or loop region,
- optionally union partitions and compact views,
- compute `tree_live_info_d` with `calculate_live_ranges`,
- query per-block `livein`/`liveout` bitmaps using the inline helpers,
- optionally run the lighter stack-variable analysis or virtual operand query path.

The inline helpers also encode important semantic choices. `region_contains_p` treats out-of-SSA and bitint maps as whole-function except for entry/exit blocks. `partition_to_var`, `version_to_var`, and `var_to_partition` consistently translate through active view mappings before dereferencing partitions. `live_on_entry` and `live_on_exit` assert that callers are not querying fixed entry/exit blocks and that the relevant bitmap arrays are present.

## Dependencies
- Depends directly on `partition.h` for the partition data type.
- Uses GCC core types such as `tree`, `basic_block`, `bitmap`, `vec<basic_block>`, `bitmap_head`, and `bitmap_obstack` supplied by surrounding GCC headers.
- Assumes `cfun`, entry/exit block macros, and SSA helper functions are available to the including translation unit.

## Integration Points
- Any GCC component needing partitioned SSA coalescing or live-range analysis includes this header.
- Out-of-SSA code relies on `var_map` semantics, especially the invariant that all members of a partition share the same base variable.
- Loop-local and whole-function analyses share the same type through `region_contains_p`.
- Consumers that only need automatic-variable liveness or virtual operand liveness can use the smaller APIs without touching full partition live-range machinery.

## Risks
- The API exposes raw pointers and mutable arrays, so callers must respect lifetime and view-remapping rules; stale partition indices are an easy misuse mode.
- `region_contains_p` has mode-dependent behavior (`outofssa_p` / `bitint`) that is compact but non-obvious, so callers may over-assume region restriction.
- Inline assertions protect some misuse in checking builds, but release builds rely on callers to avoid querying invalid blocks or partitions.
- Because the header documents PHI semantics for liveness, any caller that assumes conventional statement-order liveness around PHIs can misinterpret the bitmap results.

## Test/Build Signals
- The header defines the canonical public types and inline query points, so ABI/API breakage would surface quickly in GCC compilation.
- Checking builds benefit from `gcc_checking_assert` in helpers like `basevar_index`, `live_on_entry`, and `live_on_exit`.
- Correctness is mainly observable indirectly through users of the implementation: out-of-SSA, live-range dumps, debug output, and passes querying stack or virtual-operand liveness.
