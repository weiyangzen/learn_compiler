# Research: sources/gcc/gcc/tree-streamer.cc

## Purpose
`tree-streamer.cc` holds tree-streaming utilities shared by the reader and writer sides. Its main responsibilities are validating that all relevant tree structure kinds are handled by the streamer, maintaining the cache that maps streamed tree nodes to numeric references, and preloading well-known compiler-global tree nodes so LTO does not redundantly serialize them.

## Important APIs/Data Structures
- `unsigned char streamer_mode_table[MAX_MACHINE_MODE]`: dual-purpose mode translation table. During writeout it records which modes were seen; during input it translates on-disk mode ids to target-local `machine_mode` values.
- `streamer_check_handled_ts_structures()`: verifies every `TS_*` enum from `treestruct.def` is either explicitly streamed or intentionally ignored.
- `streamer_tree_cache_d`: cache object with `node_map`, `nodes`, `hashes`, and `next_idx`.
- Cache mutators/lookups:
  - `streamer_tree_cache_insert`
  - `streamer_tree_cache_replace_tree`
  - `streamer_tree_cache_append`
  - `streamer_tree_cache_lookup`
  - `streamer_tree_cache_create`
  - `streamer_tree_cache_delete`
- Internal preload helpers:
  - `record_common_node`
  - `preload_common_nodes`
  - `verify_common_node_recorded`

## Control Flow
- Streamer initialization creates a cache with `streamer_tree_cache_create`, optionally enabling the hash map, node vector, and hash vector depending on the caller's needs.
- Cache creation immediately calls `preload_common_nodes`, which walks known integer types, size types, and selected `global_trees` entries and inserts them into the cache in a frontend-stable order.
- `record_common_node` recursively adds dependent shared nodes for certain tree kinds:
  - pointers/arrays/references recurse into `TREE_TYPE`
  - `RECORD_TYPE` recurses through `TYPE_FIELDS`
  - `COMPLEX_TYPE` requires its component type to have been recorded already
  - many leaf/shared nodes stop recursion immediately
- Runtime inserts use `streamer_tree_cache_insert_1`, which centralizes slot selection, duplicate detection, and optional forced placement for replacement/append scenarios.
- `streamer_check_handled_ts_structures` is a defensive startup check: it marks every supported `TS_*` kind in a boolean table and asserts that no enum value was forgotten.

## Dependencies
- Depends on GCC core tree/GIMPLE headers plus `tree-streamer.h` and `cgraph.h`.
- Uses GCC containers and memory utilities: `hash_map`, `vec`, `XCNEW`, `free`.
- Depends on global tree inventories such as `integer_types`, `sizetype_tab`, `global_trees`, and frontend/target flags such as `lto_stream_offload_p`.

## Integration Points
- Shared by both tree-streamer writer and reader code through the cache API and `streamer_mode_table`.
- The cache indices become the reference ids emitted into and resolved from LTO streams.
- Preloaded common nodes are aligned with GCC startup-created global tree nodes, which avoids serializing canonical builtins and preserves pointer identity assumptions after merge.
- The mode table is also used by the inline helpers in `tree-streamer.h` to pack and unpack `machine_mode` values.

## Risks
- Cache ordering must be deterministic across frontends and LTO phases. The file explicitly skips frontend-dependent nodes such as `char_type_node`, booleans, some pragmas, and offload-sensitive `va_list` artifacts to avoid cross-invocation drift.
- `record_common_node` only handles a restricted set of tree codes and calls `gcc_unreachable` otherwise. If new "common" shapes start appearing without corresponding updates, preloading will break.
- The preload logic intentionally substitutes `error_mark_node` for null entries because the hash map cannot represent null keys. That is safe only as long as those slots are never looked up by null.
- If new `TS_*` structures are added upstream and `streamer_check_handled_ts_structures` is not updated, the assertions will fail early; if assertions are off, the omission could surface as stream corruption later.

## Test/Build Signals
- `gcc_assert`, `gcc_checking_assert`, and `gcc_unreachable` provide strong structural checks in checking builds.
- `streamer_check_handled_ts_structures` is itself a build signal: it turns enum drift into an immediate failure.
- Deterministic cache population is indirectly tested by LTO bootstrap, frontend mixing, and offload builds, where mismatched node numbering or mode translation causes reproducible failures.
