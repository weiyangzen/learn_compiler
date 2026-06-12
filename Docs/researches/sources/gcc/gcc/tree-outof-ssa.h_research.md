# Research: sources/gcc/gcc/tree-outof-ssa.h

## Purpose
`tree-outof-ssa.h` defines the public data structure and helper API used while converting GCC GIMPLE from SSA form back to normal form. It exposes the singleton state object shared between out-of-SSA rewriting, PHI expansion, and later RTL expansion.

## Important APIs/Data Structures
- `struct ssaexpand`: shared state bundle containing:
  - `var_map map`: the partition/coalescing map from SSA versions to non-SSA partitions.
  - `bitmap values`: TER-selected SSA definitions whose statements may be forwarded.
  - `rtx *partition_to_pseudo`: partition storage locations chosen for RTL expansion.
  - `bitmap partitions_for_parm_default_defs`: partitions containing parameter default definitions.
  - `bitmap partitions_for_undefined_values`: partitions containing undefined values.
- Global singleton `SA`: canonical out-of-SSA state.
- `get_rtx_for_ssa_name(tree)`: inline lookup from an SSA name to the RTL location for its partition, including partition-view remapping.
- `get_gimple_for_ssa_name(tree)`: inline TER lookup returning the defining statement only when the SSA name is marked replaceable.
- Exported functions `ssa_is_replaceable_p`, `finish_out_of_ssa`, `rewrite_out_of_ssa`, and `expand_phi_nodes`.

## Control Flow
The header expresses a staged pipeline:
1. `rewrite_out_of_ssa` prepares partitioning/coalescing and removes SSA structure.
2. `expand_phi_nodes` emits the copy sequences required to eliminate PHIs for the computed partitions.
3. Later expansion code queries `SA` through `get_rtx_for_ssa_name` and `get_gimple_for_ssa_name`.
4. `finish_out_of_ssa` releases the singleton's temporary state once RTL expansion no longer needs it.

The inline helpers assume `SA` is already populated and assert if a requested SSA name is not in any partition.

## Dependencies
- Depends on GCC internals `var_map`, `bitmap`, `rtx`, `tree`, and `gimple`.
- The semantics of the fields are implemented in `tree-outof-ssa.cc` and consumed by RTL expansion code elsewhere.

## Integration Points
- Any code participating in SSA elimination or tree-to-RTL expansion can use this header to retrieve partition storage or TER-forwardable defs.
- The singleton design means all participating code is implicitly coupled through shared mutable state rather than explicit parameter passing.

## Risks
- `SA` must be initialized and kept consistent across phases; calling the inline accessors outside the valid window will assert or read stale state.
- The partition-view remap in `get_rtx_for_ssa_name` means consumers must respect coalescing/view normalization decisions made earlier.
- TER behavior is surfaced only through a bitmap and inline query, so misuse can forward expressions past the safety checks enforced in the implementation.

## Test/Build Signals
- Header-level validation is mostly successful linkage and correct type compatibility with `tree-outof-ssa.cc`.
- Runtime validation comes from correct partition lookups during expansion and clean teardown through `finish_out_of_ssa`.
- Regressions often appear as missing RTL storage for SSA names, incorrect TER substitution, or stale singleton state after one function finishes expansion.
