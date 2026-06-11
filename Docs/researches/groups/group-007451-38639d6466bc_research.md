## `sources/mold/third-party/zstd/tests/fuzz/raw_dictionary_round_trip.c`
- Purpose: fuzz round-trip compression/decompression using a raw-content dictionary or raw prefix, then abort on size/content mismatch.
- Important symbols:
  - `roundTripTest(...)` sets random compression params via `FUZZ_setRandomParameters`, disables checksum, then alternates between `ZSTD_CCtx_refPrefix_advanced()` / `ZSTD_CCtx_loadDictionary_advanced()` and matching decode-side APIs.
  - Global `cctx` / `dctx` are reused across invocations unless `STATEFUL_FUZZING` is off.
- Dependencies: `fuzz_helpers.h`, `zstd_helpers.h`, `fuzz_data_producer.h`, `fuzz_third_party_seq_prod.h`, plus Zstd advanced dictionary APIs.
- Integration role: exercises raw-dictionary code paths and decoder symmetry under randomized parameterization; also validates small-destination behavior by shrinking `compressBound()` by one byte after checksum removal.
- Risks:
  - Dictionary bytes are taken from the same fuzz input split as payload, so failures may conflate malformed dictionary and malformed data paths.
  - Context reuse means state-reset bugs are intentionally exposed, but can complicate reproductions if `STATEFUL_FUZZING` differs.
- Study notes: the test explicitly covers both load-method variation and prefix-vs-dictionary behavior, which is important because those paths have different lifetime/reference semantics.

## `sources/mold/third-party/zstd/tests/fuzz/regression_driver.c`
- Purpose: standalone regression harness that feeds files from disk into a libFuzzer-style `LLVMFuzzerTestOneInput()`.
- Important symbols/configuration:
  - `kMaxFileSize = 1 << 27` caps input at 128 MiB.
  - `UTIL_createExpandedFNT()` or `UTIL_createFNT_fromROTable()` builds the file list depending on `UTIL_HAS_CREATEFILELIST`.
  - Tracks `ret` separately from number tested so missing/non-regular files cause failure exit without aborting the run.
- Dependencies: `fuzz.h` for the fuzz target entry point, `fuzz_helpers.h` for assertions, `util.h` for file enumeration and size helpers.
- Integration role: lets saved corpus/regression files be replayed without libFuzzer infrastructure; useful for CI or manual triage.
- Risks:
  - No isolation between files; a stateful fuzz target can carry context across corpus entries.
  - It assumes the target’s side effects are safe across repeated calls.
- Study notes: this is generic glue, not Zstd-specific logic; behavior mainly depends on the linked target and `util` portability layer.

## `sources/mold/third-party/zstd/tests/fuzz/seekable_roundtrip.c`
- Purpose: fuzz round-trip behavior for the seekable format, then verify partial decompression from a random uncompressed offset.
- Important symbols:
  - Global `ZSTD_seekable_CStream *zscs` and `ZSTD_seekable *stream`.
  - `kSeekableOverheadSize = ZSTD_seekTableFooterSize` reserves room beyond ordinary `compressBound()`.
  - Randomized knobs: compression level, checksum flag, target offset and length.
- Dependencies: `zstd.h`, `zstd_seekable.h`, fuzz helpers/data producer.
- Integration role: specifically validates `zstd_seekable` encoder/decoder interaction and repeated `ZSTD_seekable_decompress()` calls needed to fulfill one logical seek read.
- Risks:
  - The decompression loop depends on forward progress (`dSize > 0`); infinite-loop avoidance is manual.
  - Buffering assumes the seekable footer overhead constant is sufficient for generated output.
- Study notes: the key semantic check is against `src + offset` for `uncompressedSize`, so this is not full-frame round-trip but randomized window extraction correctness.

## `sources/mold/third-party/zstd/tests/fuzz/seq_prod_fuzz_example/Makefile`
- Purpose: minimal build recipe for a third-party sequence producer example object used by fuzzing.
- Important configuration:
  - `CC = clang`.
  - `CFLAGS` enables `undefined`, `address`, and `fuzzer` sanitizers and includes `../` and `../../../lib/`.
  - Default target builds only `example_seq_prod.o`, not a full executable.
- Dependencies: expects Clang/libFuzzer-style toolchain and Zstd headers in the adjacent fuzz/lib paths.
- Integration role: example consumer-side build fragment showing how an external sequence producer object should be compiled for the fuzz setup.
- Risks:
  - Hardcoded compiler/sanitizer flags reduce portability.
  - Producing only an object means callers must know how to link it into a fuzz target.
- Study notes: this is demonstration scaffolding, not the primary project build system.

## `sources/mold/third-party/zstd/tests/fuzz/seq_prod_fuzz_example/example_seq_prod.c`
- Purpose: sample third-party sequence producer implementation used to validate fuzz hooks and fallback behavior.
- Important symbols:
  - `_Thread_local size_t threadLocalState` plus heap-allocated `size_t` state from `FUZZ_createSeqProdState()`.
  - `FUZZ_seqProdSetup()` / `FUZZ_seqProdTearDown()` initialize per-thread state.
  - `FUZZ_thirdPartySeqProd(...)` asserts shared state matches thread-local state, increments both, and returns `ZSTD_SEQUENCE_PRODUCER_ERROR`.
- Dependencies: `fuzz_third_party_seq_prod.h`, `ZSTD_Sequence`, libc allocation/assert.
- Integration role: deliberately fails sequence production so fuzz targets can verify `ZSTD_c_enableSeqProducerFallback` handling when third-party producers are registered.
- Risks:
  - The contract being tested is narrow: concurrency safety via monotonically matched counters and fallback-on-error.
  - If fallback is disabled, this producer guarantees failure.
- Study notes: the function ignores all sequence-generation inputs intentionally; its value is as a behavioral probe, not as a compressor component.

## `sources/mold/third-party/zstd/tests/fuzz/sequence_compression_api.c`
- Purpose: fuzz the sequence ingestion APIs by generating arbitrary `ZSTD_Sequence` arrays, reconstructing matching source bytes, compressing via `ZSTD_compressSequences*()`, and round-tripping through decompression.
- Important symbols/configuration:
  - Large global reusable buffers: `literalsBuffer`, `generatedSrc`, `generatedSequences`, `dictBuffer`, `cdict`, `ddict`.
  - Size limits such as `ZSTD_FUZZ_GENERATED_SRC_MAXSIZE`, `ZSTD_FUZZ_MAX_NBSEQ`, `ZSTD_FUZZ_GENERATED_DICT_MAXSIZE`.
  - `generatePseudoRandomString()` seeds deterministic literals; `decodeSequences()` materializes source data from sequence metadata; `generateRandomSequences()` enforces window/block constraints, especially in `ZSTD_sf_explicitBlockDelimiters` mode.
  - `roundTripTest_compressSequencesAndLiterals()` separately exercises the literals-transfer variant and treats some errors as valid outcomes.
- Dependencies: static-linking-only Zstd symbols, `zstd_errors.h`, fuzz helpers, sequence producer hooks, raw-content CDict/DDict creation APIs.
- Integration role: high-value ABI/stability test for low-level sequence compression APIs, explicit block delimiters, dictionary attachment, sequence validation, and special-case compressor limitations.
- Risks:
  - Considerable internal state and manual source reconstruction make this target harder to reason about than ordinary round-trip fuzzers.
  - Some zero-result paths are intentionally accepted (`cannotProduce_uncompressedBlock`, `dstSize_tooSmall`), so not every input implies a strict round-trip.
  - `decodeSequences()` relies on carefully bounded offsets/window logic from `generateRandomSequences()`; bugs there could create false positives in the harness itself.
- Study notes: this file is the densest API-coverage target here. Focus on how sequence validity is synthesized relative to `windowLog`, dictionary reach-back, and explicit block boundaries.

## `sources/mold/third-party/zstd/tests/fuzz/simple_compress.c`
- Purpose: ensure one-shot compression never crashes when destination capacity is randomly undersized.
- Important symbols:
  - Reused global `ZSTD_CCtx *cctx`.
  - `bufSize` is randomized in `[0, ZSTD_compressBound(size)]`.
  - Compression level comes from shared bounds `kMinClevel` / `kMaxClevel`.
- Dependencies: `zstd.h`, `zstd_errors.h`, `zstd_helpers.h`, fuzz helpers/data producer.
- Integration role: negative-path coverage for `ZSTD_compressCCtx()`, asserting that failures collapse to `ZSTD_error_dstSize_tooSmall`.
- Risks:
  - This target assumes any error is specifically destination-too-small; if future parameter/state interactions introduce additional errors, the assertion will fail.
- Study notes: intentionally minimal; it probes API robustness rather than correctness of compressed output.

## `sources/mold/third-party/zstd/tests/fuzz/simple_decompress.c`
- Purpose: ensure one-shot decompression over arbitrary bytes never crashes, and validate header-declared content size when decompression succeeds.
- Important symbols/configuration:
  - `ZSTD_STATIC_LINKING_ONLY` to access `ZSTD_findDecompressedSize()`.
  - Output buffer size is randomized in `[0, 10 * size]`.
  - Successful decode triggers consistency checks against `ZSTD_findDecompressedSize()`.
- Dependencies: `zstd.h`, fuzz helpers, `fuzz_data_producer.h`.
- Integration role: basic decompressor hardening target, with a lightweight semantic check on parsed frame size metadata.
- Risks:
  - `10 * size` can still be smaller than true decompressed size; that is expected and part of the fuzz surface.
  - `ZSTD_findDecompressedSize()` may return `UNKNOWN`, so validation is conditional rather than strict.
- Study notes: unlike the round-trip targets, this one treats arbitrary input as potentially compressed and only asserts metadata consistency on success.

## `sources/mold/third-party/zstd/tests/fuzz/simple_round_trip.c`
- Purpose: fuzz standard one-shot compression/decompression round trips, including determinism checks and in-place decompression margin validation.
- Important symbols:
  - `getDecompressionMargin()` compares runtime `ZSTD_decompressionMargin()` with macro-derived `ZSTD_DECOMPRESSION_MARGIN()` when block-size conditions allow.
  - `roundTripTest()` has two compression modes: fully randomized parameters via `FUZZ_setRandomParameters()` or simple level-based `ZSTD_compressCCtx()`.
  - Determinism is checked by recompressing and comparing size plus `XXH64` hash of compressed output.
- Dependencies: fuzz helpers, `zstd_helpers.h`, data producer, third-party sequence producer hooks via parameter randomization.
- Integration role: broad core-compressor regression target covering frame parameters, decoder block-size limits, deterministic output, and in-place decode safety.
- Risks:
  - Determinism expectations rely on rollback of producer entropy and stable compressor state; any hidden nondeterminism will surface here.
  - The “superblock expansion” test is disabled, so that risk area is documented but currently untested.
- Study notes: this file is a central end-to-end harness for ordinary Zstd behavior, especially around parameterized compression and decompression-margin logic.

## `sources/mold/third-party/zstd/tests/fuzz/stream_decompress.c`
- Purpose: fuzz streaming decompression with randomized input chunking and output buffer behavior.
- Important symbols/configuration:
  - Global `ZSTD_DStream *dstream`.
  - `makeOutBuffer()` may produce zero-sized outputs and null `dst`; `makeInBuffer()` may produce zero-sized/null inputs while advancing the external source cursor.
  - Randomly enables `ZSTD_d_stableOutBuffer`.
- Dependencies: static-linking-only `zstd.h`, fuzz helpers, data producer.
- Integration role: targets state-machine robustness in `ZSTD_decompressStream()`, especially partial I/O and stable-output-buffer semantics.
- Risks:
  - The function uses `goto error` for any decompression error or invalid stable-buffer state, so it is crash-resistance oriented rather than correctness oriented.
  - Global `seed` is declared but unused.
- Study notes: the interesting coverage here is not successful decode, but exercising odd buffer schedules that ordinary callers rarely use.

## `sources/mold/third-party/zstd/tests/fuzz/stream_round_trip.c`
- Purpose: fuzz streaming compression/decompression round trips with randomized input/output chunk boundaries and flush/end action sequences.
- Important symbols:
  - Shared globals: `cctx`, `dctx`, persistent `cBuf`/`rBuf`, `bufSize`.
  - `compress()` randomizes `ZSTD_e_flush`, `ZSTD_e_end`, `ZSTD_e_continue`, including a null-input/null-output probe path and occasional context reset/reparameterization after frame end.
  - `decompress()` optionally propagates compressor `ZSTD_c_maxBlockSize` into `ZSTD_d_maxBlockSize`.
- Dependencies: fuzz helpers, `zstd_helpers.h`, data producer, sequence producer hooks.
- Integration role: strong coverage of streaming API state transitions, multi-frame behavior inside one logical fuzz case, and compatibility between streamed encode and decode.
- Risks:
  - `neededBufSize = ZSTD_compressBound(size) * 15` is intentionally generous because repeated flush/end patterns can heavily expand output.
  - `decompress()` asserts `ret == 0` on each stream call, so this target expects input to consist of complete frame units from its own compressor path.
- Study notes: this is the streaming analogue of `simple_round_trip.c`, but with far more state-machine surface and frame-boundary churn.

## `sources/mold/third-party/zstd/tests/fuzz/zstd_frame_info.c`
- Purpose: fuzz fast frame-inspection helpers that consume compressed input without performing full decompression.
- Important symbols:
  - Local `ZSTD_FrameHeader zfh`.
  - Calls a broad set of query APIs: content-size helpers, frame-size helpers, dict ID extraction, frame-header parsing, and `ZSTD_isFrame()`.
- Dependencies: `fuzz_helpers.h`, `zstd_helpers.h`, Zstd helper APIs.
- Integration role: lightweight parser fuzz target for header/frame metadata functions that may be used independently of decompression.
- Risks:
  - No assertions on return values; this is purely “must not crash”.
  - `size == 0` rewrites `src = NULL`, specifically probing null/empty handling.
- Study notes: useful for covering cheap parser entry points that might otherwise be underexercised by full round-trip fuzzers.

## `sources/mold/third-party/zstd/tests/fuzz/zstd_helpers.c`
- Purpose: shared fuzz utility implementation for randomized Zstd parameter generation, optional sequence-producer registration, and quick dictionary training.
- Important symbols/configuration:
  - Global compression bounds `kMinClevel = -3`, `kMaxClevel = 19`.
  - `FUZZ_randomCParams()`, `FUZZ_randomFParams()`, `FUZZ_randomParams()` generate constrained random parameter structs.
  - `FUZZ_setRandomParameters()` applies a large surface of `ZSTD_cParameter` knobs, including LDM, worker/rsyncable settings, row match finder, dict attach mode, block splitting, max block size, repcode resolution, source-size hints, and target block size.
  - `setSequenceProducerParams()` registers either third-party or built-in `simpleSequenceProducer`; fallback behavior depends on `FUZZ_THIRD_PARTY_SEQ_PROD`.
  - `FUZZ_train()` builds a fastCover dictionary from random slices of the source.
- Dependencies: static-linking-only Zstd/Zdict APIs, `sequence_producer.h`, fuzz helpers, data producer, optional third-party sequence producer hooks.
- Integration role: central configuration layer shared by many fuzz targets; it determines much of the variability and coverage breadth across the suite.
- Risks:
  - Heavy parameter randomization can generate edge combinations that are valid but difficult to reproduce without the original input and producer state.
  - `FUZZ_train()` optimizes for speed, not dictionary quality; it is intentionally unsuitable for production.
  - Sequence-producer registration changes compressor behavior materially, so target results can differ sharply depending on compile-time flags.
- Study notes: this file is the main “coverage amplifier.” Understanding which parameters are randomized here is essential for interpreting failures in the dependent fuzz targets.

## `sources/mold/third-party/zstd/tests/fuzz/zstd_helpers.h`
- Purpose: shared declarations for fuzz helper utilities and fuzz dictionary type.
- Important symbols:
  - Declares `kMinClevel`, `kMaxClevel`.
  - Declares `FUZZ_setRandomParameters()`, random parameter builders, and `FUZZ_train()`.
  - Defines `FUZZ_dict_t { void* buff; size_t size; }`.
  - Conditionally exposes `extern void* FUZZ_seqProdState;` under `FUZZ_THIRD_PARTY_SEQ_PROD`.
- Dependencies: `zstd.h`, `zstd_errors.h`, `fuzz_data_producer.h`, C linkage guards for C++.
- Integration role: API boundary between fuzz targets and `zstd_helpers.c`; also centralizes access to static-linking-only Zstd declarations via `#define ZSTD_STATIC_LINKING_ONLY`.
- Risks:
  - Consumers inherit reliance on static-linking-only internals and compile-time feature flags.
- Study notes: small but important for understanding how the fuzz suite shares parameter generation and optional third-party sequence producer state.
