# Research: sources/cmake/Utilities/cmzstd/lib/compress/zstd_preSplit.c

## Purpose
Implements a lightweight pre-splitting heuristic for full 128 KB blocks, attempting to detect a likely internal content boundary so compression can treat a heterogeneous block as two more coherent regions.

## Important APIs/Data Structures
- `Fingerprint` stores event counts and total sample count; `FPStats` holds “past” and “new” fingerprints.
- Sampling and hashing helpers:
  `hash2()`, `addEvents_generic()`, `recordFingerprint_generic()`, and generated `ZSTD_recordFingerprint_*()` specializations.
- Distance/comparison helpers:
  `fpDistance()`, `compareFingerprints()`, `mergeEvents()`, `flushEvents()`, and `removeEvents()`.
- Split heuristics:
  `ZSTD_splitBlock_fromBorders()`,
  `ZSTD_splitBlock_byChunks()`,
  and public `ZSTD_splitBlock()`.

## Control Flow
- `ZSTD_splitBlock()` accepts a fixed 128 KB block and dispatches:
  level `0` to the fast border-comparison heuristic,
  levels `1` through `4` to chunk-based analysis with increasingly denser sampling.
- `ZSTD_splitBlock_fromBorders()` builds fingerprints for the first and last 512-byte regions. If they look similar, it returns “no split” (`blockSize`). If they differ, it fingerprints the midpoint and chooses `32 KB`, `64 KB`, or `96 KB` based on which side the midpoint resembles.
- `ZSTD_splitBlock_byChunks()` fingerprints 8 KB chunks from left to right, compares each new chunk against accumulated past chunks, and returns the first boundary whose deviation crosses a penalty-adjusted threshold. If none do, it returns `blockSize`.
- Fingerprints are based on hashed 2-byte events, sampled at rates specialized per level to trade accuracy for speed.

## Dependencies
- Direct includes: compiler/alignment helpers, memory helpers, `zstd_internal.h` for static assertions, `hist.h`, and `zstd_preSplit.h`.
- Uses `HIST_add()` for the border-based heuristic and `ZSTD_memset()` for workspace/stat reset.

## Integration Points
- The single exported function, `ZSTD_splitBlock()`, is a pure heuristic component that higher-level block management can call before actual match finding or entropy coding.
- Workspace size and alignment requirements are defined jointly with `zstd_preSplit.h`.

## Risks
- The heuristic only supports full 128 KB blocks; callers passing other sizes rely on assertions rather than graceful fallback.
- Thresholds, sample rates, and hash widths are heuristic constants. Small edits can shift speed/ratio tradeoffs in non-obvious ways.
- `flushEvents()` and `removeEvents()` are currently unused in the active flow, which suggests either historical leftovers or future intent; dead utility code can become stale.

## Test/Build Signals
- Assertions validate block size, workspace alignment, and workspace size against `ZSTD_SLIPBLOCK_WORKSPACESIZE`.
- Useful tests would compare split positions across levels, verify “no split” on homogeneous data, and verify plausible mid-block split detection on synthetic two-region blocks.
