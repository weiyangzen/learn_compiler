# Research: sources/cmake/Source/cmFileTime.h

## Purpose
`cmFileTime` declares a lightweight timestamp value type for file modification times, with helpers for exact and second-granularity comparisons.

## Important APIs/Data Structures
- `TimeType` is a `long long` storing normalized modification time.
- `UtPerS` encodes platform-dependent units per second: nanoseconds on most non-Windows platforms, 100-nanosecond ticks on Windows.
- `Load` populates the timestamp from a filesystem path.
- Comparison helpers include `Older`, `Newer`, `Equal`, `Differ`, `Compare` and their second-resolution counterparts `OlderS`, `NewerS`, `EqualS`, `DifferS`, `CompareS`.

## Control Flow
Once loaded, the type is pure value logic: all compare helpers operate directly on `Time` without further filesystem calls. The second-resolution helpers deliberately collapse sub-second differences.

## Dependencies
The header is intentionally small and depends only on `<string>` plus platform macros.

## Integration Points
`cmFileTimeCache` stores this type in its map, and copy/install-style code can use it to decide whether work is necessary. The platform-specific loading logic lives in the companion `.cxx`.

## Risks
The class exposes raw unit time through `GetTime`, so callers can couple themselves to platform-dependent resolution details. The exact-compare and second-compare methods differ materially on platforms with sub-second precision.

## Test/Build Signals
Functional tests should verify exact versus second-granularity behavior and `UtPerS` assumptions per platform. Header build risk is low.
