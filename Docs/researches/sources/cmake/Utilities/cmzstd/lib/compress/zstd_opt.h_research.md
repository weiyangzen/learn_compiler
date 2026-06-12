# Research: sources/cmake/Utilities/cmzstd/lib/compress/zstd_opt.h

## Purpose
Declares the optimal-parser block compressors and the tree-update helper used to preload binary-tree match structures.

## Important APIs/Data Structures
- `ZSTD_updateTree()` is exposed whenever any binary-tree-based compressor family is enabled.
- Public block-compressor entry points:
  `ZSTD_compressBlock_btopt()`,
  `ZSTD_compressBlock_btultra()`,
  `ZSTD_compressBlock_btultra2()`,
  and their `_dictMatchState` / `_extDict` variants where supported.
- Macro aliases such as `ZSTD_COMPRESSBLOCK_BTOPT` and `ZSTD_COMPRESSBLOCK_BTULTRA2` normalize selection and collapse to `NULL` when build flags exclude a strategy.

## Control Flow
- The header itself is declarative and compile-time oriented.
- Conditional compilation distinguishes:
  tree-maintenance support,
  `btopt` availability,
  `btultra` availability,
  and the special-case absence of `btultra2` dictionary variants.
- Callers can treat the macro aliases as strategy slots in a dispatch table.

## Dependencies
- Includes `zstd_compress_internal.h` for core compressor types and repcode constants.
- Is implemented by `zstd_opt.c`, which supplies all declared functions under the matching build conditions.

## Integration Points
- Higher-level compression strategy selection can include this header to register optimal-parser entry points.
- `ZSTD_updateTree()` links dictionary loading and match-state prefill code to the same binary-tree structure the optimal parser consumes.
- The explicit comment about missing `btultra2` dictionary variants documents an integration limitation that callers must respect.

## Risks
- Because disabled strategies become `NULL` aliases, integration code must avoid unguarded calls.
- The header bakes in a strategy matrix where some combinations are intentionally unsupported; assuming symmetry across all dictionary modes would be incorrect.

## Test/Build Signals
- Build coverage across different exclusion macros is the primary signal.
- Strategy-selection tests should verify that unsupported combinations, especially `btultra2` with dictionaries, are never selected.
