# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_map.c

## Purpose
This file implements nghttp2's internal hash map using open addressing with Robin Hood hashing. It stores integer keys to opaque pointers, supports iteration, and manages its table through the library's pluggable allocator interface.

## Important APIs/Data Structures
- Public map operations: `nghttp2_map_init`, `nghttp2_map_free`, `nghttp2_map_each`, `nghttp2_map_insert`, `nghttp2_map_find`, `nghttp2_map_remove`, `nghttp2_map_clear`, `nghttp2_map_size`, and debug helper `nghttp2_map_print_distance`.
- Internal helpers:
  - `map_hash`: multiplicative hash using `map->seed` and the top `hashbits`.
  - `map_insert`: Robin Hood insertion based on bucket `psl` probe sequence length.
  - `map_resize`: allocates a larger table and reinserts all live buckets.
- Depends on `nghttp2_map_bucket` fields `psl`, `key`, and `data`.

## Control Flow
- `nghttp2_map_init` starts with an empty map and defers table allocation until first insert.
- `nghttp2_map_insert` checks a 7/8 load factor threshold; if exceeded, it allocates the initial 16-bucket table or doubles `hashbits` by calling `map_resize`, then inserts with Robin Hood swapping.
- `map_insert` probes linearly:
  - empty bucket inserts immediately,
  - lower-`psl` occupants are displaced by the incoming bucket,
  - duplicate keys return `NGHTTP2_ERR_INVALID_ARGUMENT`.
- `nghttp2_map_find` walks linearly from the hashed slot and stops early when the current probe depth exceeds the resident bucket's `psl`, which is the standard Robin Hood lookup optimization.
- `nghttp2_map_remove` finds the matching bucket, then backward-shifts subsequent buckets until it reaches an empty bucket or one at its home slot (`psl == 0`).
- `nghttp2_map_clear` zeroes the entire bucket array but preserves allocated capacity for reuse.
- `nghttp2_map_each` iterates every non-empty bucket and stops on the first nonzero callback result.

## Dependencies
- Includes `nghttp2_map.h`, standard headers, and `nghttp2_helper.h`.
- Uses allocator wrappers from `nghttp2_mem`.
- Debug printing depends on `stdio.h` and is excluded on Windows.

## Integration Points
- Any session or stream registry that needs integer-key lookup can use this map with externally owned values.
- The seed field allows callers to choose hash randomization strategy higher up the stack.
- The container is allocator-aware, so it participates in nghttp2's custom-memory configuration.

## Risks
- Values are opaque and not freed on removal or clear; callers must pair map lifecycle with their own object management.
- The hash uses top bits only and no finalization, so its quality depends on the chosen seed and key distribution.
- Robin Hood insertion/removal logic is compact but subtle; off-by-one changes in `psl` updates would break lookup termination.
- The map is not thread-safe and assumes external synchronization if shared.

## Test/Build Signals
- Build coverage is straightforward because all APIs are ordinary C functions with no platform-specific branches except the debug printer.
- Important runtime tests are insert/find/remove cycles, duplicate-key rejection, resize preservation, iteration over sparse tables, and remove-after-displacement cases.
