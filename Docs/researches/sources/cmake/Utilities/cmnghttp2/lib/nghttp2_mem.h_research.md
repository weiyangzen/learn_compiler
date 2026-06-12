# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_mem.h

## Purpose
This header declares the internal allocator wrapper API used to route memory management through `nghttp2_mem`, including access to the default allocator.

## Important APIs/Data Structures
- `nghttp2_mem *nghttp2_mem_default(void)`: returns the library's default allocator descriptor.
- Wrapper functions:
  - `nghttp2_mem_malloc`
  - `nghttp2_mem_free`
  - `nghttp2_mem_free2`
  - `nghttp2_mem_calloc`
  - `nghttp2_mem_realloc`

## Control Flow
- No control flow is defined in the header; it is a thin declaration layer over the implementation in `nghttp2_mem.c`.
- The split between `nghttp2_mem_free` and `nghttp2_mem_free2` reflects two ownership patterns: full allocator object available vs only raw free callback plus user-data retained.

## Dependencies
- Includes public `nghttp2/nghttp2.h`, which defines `nghttp2_mem`, `nghttp2_free`, and related callback signatures.

## Integration Points
- Internal containers like `nghttp2_map`, `nghttp2_pq`, and `nghttp2_rcbuf` include this header to stay allocator-pluggable.
- Any module that persists `nghttp2_free` and `mem_user_data` separately can use `nghttp2_mem_free2`.

## Risks
- Because callers generally trust these wrappers, passing a null or partially initialized `nghttp2_mem` will fail at runtime.
- The API surface is small but central; changes affect allocation behavior across most internal modules.

## Test/Build Signals
- This header is included widely, so signature drift is likely to be caught by compilation.
- Runtime behavior is exercised indirectly by nearly every allocator-aware module.
