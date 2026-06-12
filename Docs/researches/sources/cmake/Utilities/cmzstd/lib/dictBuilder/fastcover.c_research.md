# Research: sources/cmake/Utilities/cmzstd/lib/dictBuilder/fastcover.c

## Purpose
`fastcover.c` implements FASTCOVER, a faster approximate variant of COVER dictionary training for zstd. Instead of building and sorting a partial suffix array, it hashes dmers into a frequency table of size `2^f`, trades accuracy for speed through controlled collisions and acceleration parameters, and exposes both direct training and parameter-optimization entry points.

## Important APIs/data structures
- `FASTCOVER_ctx_t`: training context containing concatenated samples, offsets, train/test split counts, total dmer count, frequency table, dmer size `d`, hash-table exponent `f`, and acceleration settings.
- `FASTCOVER_accel_t`: maps an `accel` level to two behaviors:
  - `finalize`: percent of training samples used when generating entropy tables.
  - `skip`: number of dmers skipped during frequency collection.
- `FASTCOVER_defaultAccelParameters[]`: built-in accel presets for levels 1 through 10.
- `ZDICT_trainFromBuffer_fastCover()`: direct FASTCOVER training API.
- `ZDICT_optimizeTrainFromBuffer_fastCover()`: searches across `(d, k)` while keeping `f` and `accel` fixed or defaulted.
- Shared helper use from `cover.h`: `COVER_computeEpochs()`, `COVER_warnOnSmallCorpus()`, `COVER_selectDict()`, and `COVER_best_*`.

## Control flow
`ZDICT_trainFromBuffer_fastCover()` normalizes defaults (`splitPoint=1.0`, `f=20`, `accel=1`), converts `ZDICT_fastCover_params_t` into the more general `ZDICT_cover_params_t`, validates the combined parameter set, builds a `FASTCOVER_ctx_t`, warns on undersized corpora, and allocates a per-build `segmentFreqs` array. It then calls `FASTCOVER_buildDictionary()`, which partitions the corpus into epochs and repeatedly calls `FASTCOVER_selectSegment()` to find the highest-scoring segment in each epoch. The chosen bytes are copied into the dictionary from the back, and the result is finalized through `ZDICT_finalizeDictionary()`.

`FASTCOVER_ctx_init()` performs preprocessing. It computes the train/test split, validates corpus size and sample counts, fills an offsets array, allocates the `2^f` frequency table, and calls `FASTCOVER_computeFrequency()`. That function hashes each dmer with `ZSTD_hash6Ptr()` or `ZSTD_hash8Ptr()`, advances by `skip + 1`, and increments the frequency bucket directly.

`FASTCOVER_selectSegment()` mirrors COVER's sliding-window scoring but uses hashed dmer indexes instead of exact dmer ids. `segmentFreqs` tracks how many times each hash bucket appears in the active window so score only counts distinct active hashes; after selection the corresponding global bucket frequencies are zeroed.

`ZDICT_optimizeTrainFromBuffer_fastCover()` wraps the build in a search loop. For each candidate `d`, it creates one `FASTCOVER_ctx_t`, then submits one `FASTCOVER_tryParameters()` job per candidate `k`. Each job copies the base frequency table, builds dictionary content, and delegates finalization/shrink selection to `COVER_selectDict()`. The shared `COVER_best_t` chooses the lowest total compressed size and returns the best parameters to the caller.

## Dependencies
- Standard C runtime for allocation, memory ops, timing, and diagnostics.
- `../compress/zstd_compress_internal.h` for `ZSTD_hash6Ptr()` and `ZSTD_hash8Ptr()`.
- `../common/pool.h`, `../common/threading.h`, and `../common/zstd_internal.h` for optional parallel optimization and zstd error/compression support.
- `../zdict.h` and `cover.h` for the public parameter types and shared dictionary-selection helpers.

## Integration points
- FASTCOVER is the default training strategy indirectly used by `ZDICT_trainFromBuffer()` in `zdict.c`.
- Parameter conversion helpers bridge `ZDICT_fastCover_params_t` and `ZDICT_cover_params_t`, allowing shared code paths for post-build evaluation and shrinking.
- The algorithm depends on `COVER_selectDict()` and `COVER_best_*` from `cover.c`, so the two implementation files form one integrated subsystem rather than independent trainers.

## Risks
- Hash collisions are fundamental to FASTCOVER. They reduce memory and runtime, but they can blur distinct dmers and reduce dictionary quality compared with exact COVER.
- Memory usage grows exponentially with `f` because both `freqs` and `segmentFreqs` are size `2^f`; invalid tuning can allocate very large tables.
- Higher `accel` intentionally samples less data and uses fewer finalize samples, which can bias quality on uneven corpora.
- Like COVER, the train/test split is prefix/suffix based, not randomized.
- The optimized path duplicates the frequency table and candidate dictionary per job, so multithreaded searches can still become memory-bound.

## Test/build signals
- The file relies on `ZDICT_STATIC_LINKING_ONLY`, tying it to experimental/static zdict declarations.
- Parameter guards are explicit for `d`, `k`, `f`, `splitPoint`, and `accel`, so unit tests can target boundary rejection behavior directly.
- Builds should exercise both direct training and optimization APIs, plus both `d=6` and `d=8` hash paths.
- Because `FASTCOVER_hashPtrToIndex()` selects `ZSTD_hash6Ptr()` vs `ZSTD_hash8Ptr()`, integration tests should verify both code paths produce stable, non-error dictionaries.
