# Research: sources/ccache/src/ccache/core/types.hpp
## Purpose
Declares enums and helpers for cache entry kinds and compression modes.

## Important APIs/Data Structures
- `enum class CacheEntryType : uint8_t { result = 0, manifest = 1 };`
- `enum class CompressionType : uint8_t { none = 0, zstd = 1 };`
- Helper declarations for string conversion and config/integer translation.

## Control Flow
- No logic in the header; it defines stable numeric enums used in serialized metadata.

## Dependencies
- Depends on fixed-width integers, strings, and a forward-declared `Config`.

## Integration Points
- Shared by cache-entry headers, storage code, and inspection/reporting layers.

## Risks
- Numeric values are likely serialized or stored on disk; changing them is a compatibility event.

## Test/Build Signals
- The narrow API surface suggests compatibility and mapping tests matter more than implementation complexity.
