# Research: sources/cmake/Utilities/cmzstd/lib/dictBuilder/cover.c

## Purpose
`cover.c` implements zstd's COVER dictionary-training algorithm and its parameter-search path. It builds a training context over concatenated samples, scores repeated `d`-byte substrings across samples, assembles profitable segments into raw dictionary content, finalizes that content into a zstd dictionary, and optionally evaluates multiple `(k, d)` configurations to keep the best result.

## Important APIs/data structures
- `COVER_ctx_t`: owns the sample view, sample offsets, train/test split counts, dmer-to-id mapping, and frequency table reused across dictionary builds for a fixed `d`.
- `COVER_map_t`: a fixed-size open-addressing hash map used to track active dmers while sliding a segment window.
- `COVER_segment_t` and `COVER_epoch_info_t` from `cover.h`: represent selected segment ranges and epoch partitioning.
- `COVER_best_t` from `cover.h`: thread-safe accumulator for optimization jobs, storing the best dictionary bytes, parameters, and measured compressed size.
- `ZDICT_trainFromBuffer_cover()`: direct COVER training entry point.
- `ZDICT_optimizeTrainFromBuffer_cover()`: parameter search entry point that evaluates many candidate parameter sets.
- `COVER_selectDict()`: post-processing helper that finalizes a raw dictionary and optionally shrinks it while respecting a regression tolerance.
- `COVER_checkTotalCompressedSize()`: measures dictionary quality by compressing held-out samples with `ZSTD_createCDict()` and `ZSTD_compress_usingCDict()`.

## Control flow
`ZDICT_trainFromBuffer_cover()` validates parameters and dictionary capacity, forces `splitPoint=1.0`, initializes `COVER_ctx_t`, warns on undersized corpora, allocates the active-dmer map, and calls `COVER_buildDictionary()`. `COVER_buildDictionary()` divides the dmer corpus into epochs via `COVER_computeEpochs()`, repeatedly calls `COVER_selectSegment()` to choose the highest-scoring window in each epoch, copies chosen bytes into the dictionary buffer from the back, and stops when the buffer fills or epochs stop yielding score.

`COVER_ctx_init()` is the main preprocessing stage. It computes train/test splits, validates corpus sizes, allocates `suffix`, `dmerAt`, and `offsets`, builds a partial suffix array of sample positions, stable-sorts those positions by the first `d` bytes, and groups equal dmers with `COVER_groupBy()` / `COVER_group()`. `COVER_group()` stores a compact dmer id per position and records a frequency equal to the number of samples containing that dmer at least once.

`COVER_selectSegment()` runs a sliding window over one epoch. It uses `COVER_map_t` to count which dmer ids are currently in the window, increments score only on first inclusion of a dmer, trims leading and trailing zero-frequency positions from the chosen segment, then zeroes all covered dmer frequencies so later epochs focus on uncovered content.

`ZDICT_optimizeTrainFromBuffer_cover()` broadens this into a search loop. For each candidate `d` it builds one reusable `COVER_ctx_t`, then iterates candidate `k` values. Each pair becomes a `COVER_tryParameters_data_t` job passed either directly or through `POOL_add()`. `COVER_tryParameters()` copies the base frequency table, builds candidate content, runs `COVER_selectDict()` to finalize and possibly shrink it, then reports into `COVER_best_finish()`. After all jobs for a given `d` drain, the context is destroyed; after the full search, the best dictionary bytes and selected parameters are copied out.

## Dependencies
- Standard C runtime for allocation, sorting, timing, and diagnostics.
- `../common/mem.h` and `../common/bits.h` for typed loads and bit helpers.
- `../common/threading.h` and `../common/pool.h` for mutex/cond coordination and optional worker-pool execution.
- `../common/zstd_internal.h` and `../zdict.h` for zstd error codes, compressor/dictionary APIs, public parameter types, and dictionary finalization.
- Platform-specific `qsort_r` / `qsort_s` / `mergesort` variants, with a C90 fallback that uses a global `g_coverCtx`.

## Integration points
- Consumes `ZDICT_cover_params_t` declared in `zdict.h`, especially `k`, `d`, `steps`, `nbThreads`, `splitPoint`, `shrinkDict`, and nested `zParams`.
- Produces raw content that is always passed through `ZDICT_finalizeDictionary()` before external return.
- Shares support logic with `fastcover.c` through `cover.h`, notably `COVER_best_*`, `COVER_computeEpochs()`, `COVER_warnOnSmallCorpus()`, and dictionary-selection helpers.
- Uses zstd compression as the evaluation metric, so optimization quality depends on `compressionLevel` in `parameters.zParams`.

## Risks
- `COVER_map_t` is intentionally non-resizing and assumes the chosen capacity can never overflow; misuse would loop forever in probing code.
- The non-reentrant C90 sorting fallback stores context in global `g_coverCtx`, which is a portability compromise and unsafe for concurrent sorts in the same process.
- Memory demand is high: the implementation allocates per-byte scratch state (`suffix`, `dmerAt`, copied frequency arrays, per-job dictionaries), and optimization multiplies that cost by thread count.
- The train/test split is positional, not randomized. If samples are ordered by time or type, evaluation quality may be biased.
- Shrink selection in `COVER_selectDict()` repeatedly finalizes and recompresses held-out samples, which increases runtime and adds more failure surfaces around allocation or compression errors.

## Test/build signals
- The file is guarded with `ZDICT_STATIC_LINKING_ONLY`, signaling dependence on experimental/static zdict APIs.
- Many functions return zstd-style error codes (`ERROR(...)`, `ZSTD_isError()`), which indicates callers and tests should assert error propagation rather than errno-like behavior.
- Logging uses `notificationLevel`/`g_displayLevel`, so build or integration tests can exercise progress/error paths without changing functional output.
- Multithread behavior is conditional through `POOL_create()` and pthread wrappers, so builds without multithreading support should still exercise the single-thread fallback path.
