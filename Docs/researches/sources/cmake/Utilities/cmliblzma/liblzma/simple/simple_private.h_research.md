# Research: sources/cmake/Utilities/cmliblzma/liblzma/simple/simple_private.h

## Purpose
Defines the private wrapper state and initializer contract shared by all simple/BCJ filters.

## Important APIs/data structures
- `lzma_simple_coder` fields:
  - downstream coder `next`
  - stream-end and direction flags
  - architecture-specific callback `filter`
  - optional per-filter state `simple`
  - current address position `now_pos`
  - flexible internal buffer bookkeeping `allocated`, `pos`, `filtered`, `size`, `buffer[]`
- Internal initializer:
  - `lzma_simple_coder_init(...)`

## Control flow
This header encodes the wrapper model: architecture-specific transforms are pure byte-to-byte callbacks, while the shared wrapper handles buffering, position tracking, and filter-chain integration using the state stored here.

## Dependencies
- Includes `simple_coder.h`.
- Uses core liblzma types like `lzma_next_coder`, `lzma_filter_info`, and `lzma_allocator`.

## Integration points
- Shared by `simple_coder.c` and every architecture-specific simple filter.
- The `alignment` and `unfiltered_max` arguments of `lzma_simple_coder_init()` let each architecture describe how much trailing data may need buffering.

## Risks
- The flexible-array buffer and bookkeeping fields are tightly coupled to the wrapper algorithm; changing one without the other will break stream boundary handling.
- `now_pos` tracks only the low 32 bits of position, which is enough for these transforms but is still an explicit design limit.

## Test/build signals
- Build signal: internal-only header that centralizes the ABI between generic wrapper code and per-architecture transforms.
- Runtime-related signal: comments clearly state that all current simple filters use the same function for encode and decode with only a boolean mode switch.
