# Research: sources/gcc/gcc/tree-ssanames.cc

## Purpose
This file manages the lifetime and metadata of `SSA_NAME` nodes. It allocates, reuses, releases, and compacts SSA names; stores and updates pointer/range facts attached to SSA names; duplicates those facts across copies; and provides a cleanup pass that shrinks the SSA version namespace after names are released.

## Important APIs/Data Structures
- Global counters `ssa_name_nodes_reused` and `ssa_name_nodes_created`.
- Per-function free lists via `FREE_SSANAMES(fun)` and `FREE_SSANAMES_QUEUE(fun)`.
- Range-info helpers: `range_info_p`, `range_info_alloc/free/get_range/set_range`.
- Lifecycle APIs: `init_ssanames`, `fini_ssanames`, `make_ssa_name_fn`, `release_ssa_name_fn`, `flush_ssaname_freelist`, `release_defs`.
- Metadata APIs: `set_range_info`, `set_nonzero_bits`, `set_bitmask`, `get_nonzero_bits`, `get_known_nonzero_bits`, `ssa_name_has_boolean_range`.
- Pointer-info APIs: `get_ptr_info`, `get_ptr_info_alignment`, `set_ptr_info_alignment`, `adjust_ptr_info_misalignment`, `set_ptr_nonnull`, `mark_ptr_info_alignment_unknown`.
- Duplication/reset APIs: `copy_ssa_name_fn`, `duplicate_ssa_name_fn`, `duplicate_ssa_name_ptr_info`, `duplicate_ssa_name_range_info`, `maybe_duplicate_ssa_info_at_copy`, `reset_flow_sensitive_info`, `reset_flow_sensitive_info_in_bb`, `replace_ssa_name_symbol`.
- `flow_sensitive_info_storage`: helper object to save/restore transient range/alignment/nullness state.
- `pass_release_ssa_names`: compacts live SSA names after free-list release.

## Control Flow
Initialization begins with `init_ssanames()`, which reserves the SSA-name vector, reserves version `0`, clears free lists, and resets renaming flags. `make_ssa_name_fn()` then allocates new names either by explicit version, by popping the reusable free list, or by extending the vector. It fills in type, associated symbol/identifier, defining statement, range or ptr-info slots, and immediate-use ring initialization.

Release is two-stage. `release_ssa_name_fn()` refuses to free default defs or names still registered for pending SSA update. Otherwise it preserves debug info if needed, unlinks all immediate uses, removes the name from the main SSA vector, clears the node body, restores only enough identity to remain a valid `SSA_NAME`, marks it `SSA_NAME_IN_FREE_LIST`, and appends it to the pending queue. `flush_ssaname_freelist()` later merges the queue into the main free list and resets SCEV caches if any names were released.

Metadata handling is split by type. Pointer SSA names lazily allocate `ptr_info_def` via `get_ptr_info()`, then record alignment/misalignment and nullness. Non-pointer names can carry global range info in a `vrange_storage` object; `set_range_info()` intersects exported ranges, updates range-query state, and for pointers uses nonnull facts instead. Helpers such as `get_nonzero_bits()` and `ssa_name_has_boolean_range()` derive bit/range facts directly from attached metadata and sometimes one level of defining `BIT_AND_EXPR`/`BIT_IOR_EXPR`.

Duplication utilities preserve metadata across copy-like transformations: `copy_ssa_name_fn()` copies naming shape, `duplicate_ssa_name_fn()` clones ptr/range info, and `maybe_duplicate_ssa_info_at_copy()` moves metadata from a destination to a source when a same-block SSA copy might be optimized away. Cleanup culminates in `release_free_names_and_compact_live_names()`, invoked by `pass_release_ssa_names`, which discards the free list and renumbers surviving SSA names densely while preserving relative order.

## Dependencies
- Core SSA/GIMPLE/tree support from `ssa.h`, `tree-into-ssa.h`, and `tree-ssa.h`.
- Scalar evolution cache invalidation via `tree-scalar-evolution.h`.
- Global and active range-query support via `value-query.h` and `value-range-storage.h`.
- CFG iteration for verification and reset helpers.

## Integration Points
Every pass that creates, copies, or releases SSA names depends on this file’s invariants. Range propagation, VRP-like analyses, pointer alignment consumers, and boolean-range users query the metadata APIs here. The release/compact pass is used to reduce memory footprint during long optimization pipelines, especially in IPA/LTO contexts.

## Risks
- SSA version numbers are intentionally reusable and later compacted; code that assumes monotonic or stable numbering across transformations will break.
- `release_ssa_name_fn()` aggressively clears node contents; any stale references to released names are dangerous and often only caught in checking builds.
- Metadata duplication is type-sensitive and conservative; incorrect copying of points-to or range state across control-flow regions would be unsound.
- Range info and pointer flow-sensitive info are stored separately and reset differently, so passes must use the right helper for the underlying type.

## Test/Build Signals
Signals include correct freelist verification under checking builds, no leaked or double-freed SSA names, stable immediate-use rings after reuse, preserved range/pointer facts through safe copies, and successful execution of `pass_release_ssa_names` without breaking later SSA consumers. The file also emits statistics counters and optional dump information for allocation/reuse tracking.
