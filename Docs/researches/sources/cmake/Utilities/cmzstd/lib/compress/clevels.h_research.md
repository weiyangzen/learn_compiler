# Research: sources/cmake/Utilities/cmzstd/lib/compress/clevels.h

## Purpose
This header provides the built-in mapping from user-visible zstd compression levels to concrete `ZSTD_compressionParameters`. It is effectively a static tuning table used by the compressor to select a search strategy and resource budget based on requested level and coarse source-size tier.

## Important APIs/Data Structures
- `#define ZSTD_MAX_CLEVEL 22`: highest predefined level in this table.
- `static const ZSTD_compressionParameters ZSTD_defaultCParameters[4][ZSTD_MAX_CLEVEL+1]`:
  - first dimension selects one of four source-size regimes:
    - default for `> 256 KB`
    - `<= 256 KB`
    - `<= 128 KB`
    - `<= 16 KB`
  - second dimension selects the base-for-negative-levels slot plus levels `1..22`
  - each row stores window log, chain log, hash log, search log, minimum match length, target length, and strategy such as `ZSTD_fast`, `ZSTD_lazy2`, `ZSTD_btopt`, or `ZSTD_btultra2`

## Control Flow
There is no runtime logic in this header. Control flow happens in callers that index into the static table after choosing the correct source-size bucket and compression level. The first entry in each bucket is annotated as the base for negative levels, implying that level-normalization logic elsewhere derives negative settings from this anchor.

## Dependencies
- Defines `ZSTD_STATIC_LINKING_ONLY` and includes `../zstd.h` to expose `ZSTD_compressionParameters` and strategy enums.

## Integration Points
- Any compressor component that translates a requested level into implementation parameters depends on this table.
- The table complements the entropy coding files in this subset indirectly by steering how aggressively the upstream match finder and block compressor try to generate compressible symbol distributions.

## Risks
- These values are performance policy encoded as data. Small changes can alter memory use, speed, and ratio across many workloads.
- The comments indicate source-size thresholds are part of the contract; mismatched caller bucket selection would use the wrong tuning regime.
- Since the table is static and internal, downstream code must not assume the public compression level number directly implies any single parameter.

## Test/Build Signals
- Compilation ensures `ZSTD_compressionParameters` layout matches the initializer shape.
- Regression signals would come from benchmark suites measuring compression ratio and speed at each level and size tier.
- Negative-level handling is not implemented here, so tests around that behavior must exercise the caller that interprets the base slot.
