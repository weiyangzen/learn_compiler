# Research: sources/cmake/Utilities/cmzstd/lib/dictBuilder/cover.h

## Purpose
`cover.h` is the internal coordination header shared by COVER and FASTCOVER dictionary builders. It exposes the common data structures and helper functions needed for epoch planning, best-result tracking, dictionary post-selection, and sample-size accounting.

## Important APIs/data structures
- `COVER_best_t`: synchronization and result-ownership structure containing a mutex, condition variable, live job count, best dictionary buffer, selected `ZDICT_cover_params_t`, and best compressed-size score.
- `COVER_segment_t`: describes a candidate or selected source segment with `begin`, `end`, and `score`.
- `COVER_epoch_info_t`: contains epoch count and epoch size for segment selection passes.
- `COVER_dictSelection_t`: owns a finalized dictionary candidate plus its size and total compressed-size score.
- Public internal helpers:
  - `COVER_computeEpochs()`
  - `COVER_warnOnSmallCorpus()`
  - `COVER_checkTotalCompressedSize()`
  - `COVER_sum()`
  - `COVER_best_init()`, `COVER_best_wait()`, `COVER_best_destroy()`, `COVER_best_start()`, `COVER_best_finish()`
  - `COVER_dictSelectionIsError()`, `COVER_dictSelectionError()`, `COVER_dictSelectionFree()`, `COVER_selectDict()`

## Control flow
This header does not implement behavior, but it defines the contract for the common optimization pipeline. Worker jobs call `COVER_best_start()` before launch and `COVER_best_finish()` when they complete. The main optimizer calls `COVER_best_wait()` to block until all live jobs finish, then reads the winning dictionary and parameters. Training paths use `COVER_computeEpochs()` to decide how to partition the dmer corpus, `COVER_warnOnSmallCorpus()` for heuristics-only diagnostics, and `COVER_selectDict()` after raw segment assembly to finalize or shrink a candidate dictionary.

## Dependencies
- `../common/threading.h` for `ZSTD_pthread_mutex_t` and `ZSTD_pthread_cond_t`.
- `../common/mem.h` for basic fixed-width types such as `U32` and `BYTE`.
- `../zdict.h` for the public experimental parameter structs used by the training implementations.

## Integration points
- `cover.c` provides the implementation of every symbol declared here.
- `fastcover.c` depends on this header for segment/epoch structures, optimization coordination, and dictionary-evaluation helpers instead of reimplementing them.
- The nested `ZDICT_cover_params_t` inside `COVER_best_t` and several function signatures ties this header directly to the experimental zdict API surface.

## Risks
- Thread safety is only guaranteed insofar as the implementation behind `COVER_best_t` is built with multithread-capable zstd threading support; the header itself cannot enforce that build property.
- `COVER_dictSelection_t` uses ownership-bearing raw pointers, so callers must consistently call `COVER_dictSelectionFree()` on successful allocations to avoid leaks.
- The helper surface is broad for an internal header; changes to any structure layout can ripple across both COVER and FASTCOVER implementations.

## Test/build signals
- `ZDICT_STATIC_LINKING_ONLY` is enabled before including `../zdict.h`, indicating these declarations rely on static-only/experimental zdict definitions.
- The presence of threading primitives in the struct layout implies ABI sensitivity across builds; tests should cover both single-thread and multithread dictionary optimization paths.
- Because the file is purely declarative, build success here mainly signals header compatibility between `cover.c`, `fastcover.c`, and `zdict.h`.
