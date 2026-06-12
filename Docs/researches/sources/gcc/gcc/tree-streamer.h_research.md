# Research: sources/gcc/gcc/tree-streamer.h

## Purpose
`tree-streamer.h` is the public interface for GCC tree streaming. It declares the reader/writer entry points, defines the cache object used for tree reference deduplication, and provides the inline mode-packing helpers that bridge generic bitpacking code with LTO-specific mode translation.

## Important APIs/Data Structures
- `struct streamer_tree_cache_d`:
  - `hash_map<tree, unsigned> *node_map`: maps a tree node to its stream slot.
  - `vec<tree> nodes`: slot-to-node table.
  - `vec<hashval_t> hashes`: optional parallel hash storage.
  - `unsigned next_idx`: next reference id.
- Reader-side declarations:
  - `streamer_read_string_cst`
  - `streamer_alloc_tree`
  - `streamer_read_tree_body`
  - `streamer_get_pickled_tree`
  - `streamer_read_tree_bitfields`
- Writer-side declarations:
  - `streamer_write_string_cst`
  - `streamer_write_tree_header`
  - `streamer_write_tree_bitfields`
  - `streamer_write_tree_body`
  - `streamer_write_integer_cst`
- Shared cache API:
  - `streamer_check_handled_ts_structures`
  - `streamer_tree_cache_insert`
  - `streamer_tree_cache_replace_tree`
  - `streamer_tree_cache_append`
  - `streamer_tree_cache_lookup`
  - `streamer_tree_cache_create`
  - `streamer_tree_cache_delete`
- Inline accessors:
  - `streamer_tree_cache_get_tree`
  - `streamer_tree_cache_get_hash`
- Inline mode helpers:
  - `bp_pack_machine_mode`
  - `bp_unpack_machine_mode`

## Control Flow
- This header does not implement full streaming logic, but it defines the call boundaries used by the rest of the LTO streamer.
- Typical write-side flow implied by the interface is:
  1. allocate/maintain a `streamer_tree_cache_d`
  2. emit a tree header
  3. emit packed scalar fields
  4. emit pointer body references
- Typical read-side flow mirrors that:
  1. allocate a tree skeleton from the header tag
  2. read packed scalar state
  3. read pointer references/body
  4. resolve cached references through `streamer_get_pickled_tree`
- `bp_pack_machine_mode` updates `streamer_mode_table` as a side effect before packing the enum.
- `bp_unpack_machine_mode` consults `lto_input_block::file_data` to translate a serialized mode id through `mode_table` when target-local remapping is needed.

## Dependencies
- Includes `streamer-hooks.h` and `data-streamer.h`, so it sits at the boundary between tree-specific logic and generic byte/bit stream machinery.
- Uses GCC core types such as `tree`, `machine_mode`, `bitpack_d`, `hash_map`, and `vec`.
- Depends on `lto_input_block` metadata layout for mode unpacking.

## Integration Points
- Included by both input and output tree-streamer implementations and by callers that need to stream or reconstruct tree nodes.
- Connects generic data-streaming utilities to tree-aware serialization policy.
- The inline mode helpers are an important ABI point between serialized LTO files and target-specific mode numbering.

## Risks
- The header encodes assumptions about cache semantics and reader/writer sequencing without enforcing them at the type level. Misordered calls in implementations would still compile.
- `bp_unpack_machine_mode` trusts `file_data->mode_bits` and optional `mode_table`; a malformed or mismatched stream could decode to invalid or unintended modes unless higher-level validation catches it.
- Because the cache exposes raw vectors and map pointers, misuse by callers can violate slot consistency or optional-storage expectations.

## Test/Build Signals
- The main build signal is compile-time coupling: any reader/writer signature drift or missing declaration causes immediate integration failures.
- The inline mode helpers are exercised indirectly by all tree streaming of types/decls whose layout depends on `machine_mode`.
- Cache accessor inlines are minimal, so practical validation comes from LTO stream round-trips rather than isolated tests.
