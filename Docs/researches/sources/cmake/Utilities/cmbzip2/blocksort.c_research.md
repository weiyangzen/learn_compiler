# Research: sources/cmake/Utilities/cmbzip2/blocksort.c

## Purpose
This source file implements the core block-sorting stage used by libbzip2 during compression. It chooses between a main suffix-sorting algorithm and a fallback algorithm for highly repetitive data, ultimately computing the sorted rotation order and the `origPtr` primary index needed for the Burrows-Wheeler transform output.

## Important APIs/Data Structures
- `fallbackSimpleSort`, `fallbackQSort3`, and `fallbackSort` implement the backup path used for smaller or highly repetitive blocks.
- `mainGtU`, `mainSimpleSort`, `mainQSort3`, and `mainSort` implement the faster primary sorting path for large blocks.
- Macros such as `SET_BH`, `ISSET_BH`, `BIGFREQ`, `SETMASK`, and the various stack/pivot helpers encode tight inner-loop data-structure operations over bucket tables and boundary bitmaps.
- The public entry point is `BZ2_blockSort(EState* s)`, which consumes `s->ptr`, `s->block`, `s->ftab`, `s->arr1`, `s->arr2`, `s->nblock`, `s->verbosity`, and `s->workFactor` and sets `s->origPtr`.

## Control Flow
- `BZ2_blockSort()` chooses the fallback path immediately for blocks smaller than 10000 bytes; otherwise it computes the aligned `quadrant` workspace, derives a work budget from `workFactor`, and invokes `mainSort()`.
- `mainSort()` builds frequency tables and refines large/small buckets, using quadrant descriptors to cache partial ordering information and reduce full string comparisons during sorting.
- If the main sort exhausts its work budget, `BZ2_blockSort()` logs that the data is too repetitive and reruns the block through `fallbackSort()` to guarantee progress.
- After whichever sort path finishes, `BZ2_blockSort()` scans `ptr[]` to locate the position where the original block index `0` ended up and stores that in `s->origPtr`.

## Dependencies
- The file depends on `bzlib_private.h` for shared libbzip2 types, macros like `AssertH`/`VPrintf*`, constants such as `BZ_N_OVERSHOOT`, and the definition of `EState`.
- It is an internal compression component rather than a standalone program; callers must provide correctly initialized work arrays in `EState`.

## Integration Points
- This file is compiled into the bundled `cmbzip2` library by `Utilities/cmbzip2/CMakeLists.txt`.
- Its exported `BZ2_blockSort()` is part of the compression pipeline alongside the other vendored libbzip2 sources.

## Risks
- The implementation is highly optimized C with many macros and hand-managed temporary arrays, so off-by-one or budget-accounting bugs are hard to diagnose and could corrupt compressed output.
- Behavior depends on block size, repetition patterns, and the `workFactor` heuristic; performance regressions or determinism issues can arise if the fallback threshold logic changes.
- Because this is imported third-party code, local modifications should be minimal; otherwise future vendor syncs become harder.

## Test/Build Signals
- The best signal is correct compression/decompression round-tripping through libbzip2 using varied data shapes, especially highly repetitive inputs that exercise the fallback sort.
- Verbose builds or debug assertions from upstream libbzip2 are useful during integration because the file contains internal `AssertH` and `VPrintf` hooks.
