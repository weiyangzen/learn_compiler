# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_map.h

## Purpose
This header defines nghttp2's internal integer-key hash map interface and the bucket/map layouts that its implementation uses.

## Important APIs/Data Structures
- `nghttp2_map_key_type`: signed 32-bit key type.
- `nghttp2_map_bucket`: holds probe sequence length `psl`, the integer `key`, and opaque `data`.
- `nghttp2_map`: owns the bucket table, allocator pointer, hash seed, item count, and hash width.
- Declares lifecycle and lookup APIs plus `nghttp2_map_each` and optional debug dump support.

## Control Flow
- The header itself has no behavior, but its fields reveal the implementation model:
  - `hashbits` determines table size as `1 << hashbits`,
  - `psl` supports Robin Hood probing,
  - `size` tracks live entries independently of capacity.

## Dependencies
- Includes public `nghttp2/nghttp2.h` and internal allocator header `nghttp2_mem.h`.
- Uses `HAVE_CONFIG_H` convention for platform configuration.

## Integration Points
- Callers can embed or stack-allocate `nghttp2_map` and then initialize it with an allocator and seed.
- The exposed struct definitions allow performance-sensitive code to inspect size or bucket layout directly, though the intended API is through the declared functions.
- `nghttp2_map_each` gives callers a way to free owned values before `nghttp2_map_free`.

## Risks
- Because struct layouts are public to internal code, changing field order or meaning is a broad internal ABI change.
- The interface documents that stored entries are not freed automatically; misuse can leak memory.
- Direct access to map internals by callers would make future implementation swaps harder.

## Test/Build Signals
- Header breakage should surface wherever containers or registries include it.
- Behavioral coverage depends on the map implementation tests rather than anything in the header itself.
