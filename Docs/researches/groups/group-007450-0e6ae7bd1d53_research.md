## `sources/mold/third-party/zstd/tests/cli-tests/run.py`
- Purpose: main CLI-test harness for zstd shell/script tests; discovers test files, prepares per-suite/per-test scratch dirs, runs subprocesses, and checks exit/stdout/stderr expectations.
- Key symbols/config: `ZSTD_SYMLINKS`, exclusion lists, `Options`, `TestCase`, `TestSuite`, `get_all_tests()`, `resolve_listed_tests()`, `run_tests()`, `setup_zstd_symlink_dir()`. Matching supports exact files, glob files, and `.exit`; `glob_diff()` adds an `...` wildcard line semantics.
- Dependencies/integration: uses filesystem layout under `tests/cli-tests`, injects `ZSTD_*` binary paths and `PATH`, strips ambient `ZSTD*` env vars for reproducibility, and creates a `bin/symlinks` directory used by symlink tests.
- Risks/study notes: `_check_output()` says missing expectation means output should be empty, but implementation marks it as “ignored!” and never checks emptiness; `ignore_name` is computed but unused; output diffing shells out to external `diff`.

## `sources/mold/third-party/zstd/tests/cli-tests/zstd-symlinks/zstdcat.sh`
- Purpose: smoke test for `zstdcat` behavior when invoked through installed symlinks and a freshly created local symlink.
- Key symbols/config: simple `set -e`; calls `zstdcat` with different `.zst`/plain argument combinations, then `ln -s $(which zstd) ./zstdcat`.
- Dependencies/integration: relies on `run.py` having placed symlinked zstd binaries on `PATH`, and on test fixture files like `hello.zst`, `world.zst`, `hello`, `world`.
- Risks/study notes: uses `which zstd` and shell word splitting; assumes POSIX `sh` plus symlink support.

## `sources/mold/third-party/zstd/tests/datagencli.c`
- Purpose: standalone test-data generator CLI for compressible or lorem-style output on stdout.
- Key symbols/config: size macros (`KB/MB/GB`), defaults (`SIZE_DEFAULT`, `SEED_DEFAULT`, `COMPRESSIBILITY_DEFAULT`), `usage()`, and `main()` option parser for `-g`, `-s`, `-P`, hidden `-L`, and `-v`.
- Dependencies/integration: calls `RDG_genStdout()` from `datagen.h` for controlled compressibility and `LOREM_genOut()` from `loremOut.h` for default data; used by higher-level test tooling via `DATAGEN_BIN`.
- Risks/study notes: parser is hand-rolled and permissive; hidden `-L` changes literal distribution only on the `RDG_genStdout()` path; default mode switches to lorem text unless `-P` was supplied.

## `sources/mold/third-party/zstd/tests/decodecorpus.c`
- Purpose: corpus generator and decoder self-test tool that synthesizes random zstd frames or raw compressed blocks, optionally with dictionaries, then either writes them out or validates decoding paths.
- Key symbols/config: large global buffers, `frame_t`, `dictInfo`, `opts`, `generateFrame()`, `generateCompressedBlock()`, `runTestMode()`, `generateCorpus()`, `generateCorpusWithDict()`, plus many helpers for frame headers, literals, sequences, blocks, checksums, and random distributions.
- Dependencies/integration: tightly coupled to zstd internals via `zstd_internal.h`, `zdict.h`, `compress/zstd_compress.c`, `decompress/zstd_decompress_block.h`, FSE/HUF helpers, and deprecated block decompression APIs; also drives dictionary generation with `ZDICT_finalizeDictionary()`.
- Risks/study notes: this is ABI-sensitive test tooling, not a stable public-API client; it relies on private structs/constants and duplicated encoder logic. Static buffer limits (`MAX_DECOMPRESSED_SIZE_LOG`, `g_maxBlockSize`) bound generation, and command-line options `--block-type` / `--literal-type` allocate small heap objects without cleanup, acceptable only because this is short-lived CLI code.

## `sources/mold/third-party/zstd/tests/external_matchfinder.c`
- Purpose: test implementation for external sequence-producer scenarios, including both valid sequence generation and deliberately invalid/error cases.
- Key symbols/config: `simpleSequenceProducer()` builds matches from a tiny hash table; `zstreamSequenceProducer()` switches on `EMF_testCase` and emits zero sequences, one big literal sequence, many sequences, invalid offsets/lengths, or error sentinel returns.
- Dependencies/integration: depends on `external_matchfinder.h` and `zstd_compress_internal.h` for `ZSTD_Sequence`, hashing, counting, and match-length constants; intended for tests around zstd’s external sequence producer API.
- Risks/study notes: `outSeqsCapacity` is ignored in both the simple and synthetic cases, so correctness assumes the caller provisioned enough sequence slots; invalid cases intentionally violate API contracts to test validation.

## `sources/mold/third-party/zstd/tests/external_matchfinder.h`
- Purpose: header exposing the external matchfinder test enum and callback prototype.
- Key symbols/config: `EMF_testCase` enumerates success, malformed-sequence, and error-return modes; `zstreamSequenceProducer()` matches zstd’s external sequence producer signature.
- Dependencies/integration: defines `ZSTD_STATIC_LINKING_ONLY` before including `zstd.h`, so it expects static-linking-only declarations to be available.
- Risks/study notes: enum values are part of test-case selection state shared with `external_matchfinder.c`; consumers should treat it as test-only surface.

## `sources/mold/third-party/zstd/tests/fullbench.c`
- Purpose: benchmark harness for many zstd compression/decompression entry points, including some internal-only block/literals/sequence operations.
- Key symbols/config: `PrepResult`, many `local_ZSTD_*` wrappers, scenario table `kScenarios`, `benchMem()`, `benchSample()`, `benchFiles()`, and `--zstd=` parameter parsing into `ZSTD_compressionParameters`.
- Dependencies/integration: mixes public API (`zstd.h`) with internal headers/functions (`zstd_internal.h`, `zstd_decompress_internal.h`, `ZSTD_decodeSeqHeaders`, `ZSTD_decodeLiteralsBlock_wrapper`), plus benchmark helpers from `benchfn.h`/`benchzstd.h`.
- Risks/study notes: internal scenarios are compiled only without `ZSTD_DLL_IMPORT`, so this file straddles stable and unstable APIs. Global singleton contexts (`g_zcc`, `g_zdc`, `g_cstream`, `g_dstream`) simplify benchmarking but make state reuse part of measured behavior.

## `sources/mold/third-party/zstd/tests/fuzz/Makefile`
- Purpose: builds the fuzzing binaries, regression driver archive, and downloadable seed corpora for zstd fuzz targets.
- Key symbols/config: imports `../../lib/libzstd.mk`; defines `FUZZ_CPPFLAGS`, warning-heavy `FUZZ_EXTRA_FLAGS`, duplicated object sets for round-trip vs decompress builds, `FUZZ_TARGETS`, corpora download rules, and `regressiontest`.
- Dependencies/integration: compiles zstd library sources directly into fuzzers, includes `programs/util.c`, optional external sequence-producer object via `THIRD_PARTY_SEQ_PROD_OBJ`, and links a configurable `LIB_FUZZING_ENGINE`.
- Risks/study notes: object-name rewriting is intricate and easy to break; the `$(subst $\./,...)` transforms are suspicious-looking and worth checking if path handling changes. Fuzz builds deliberately force `-DZSTD_MULTITHREAD` and legacy support on.

## `sources/mold/third-party/zstd/tests/fuzz/block_decompress.c`
- Purpose: crash-only fuzz target for raw zstd block decompression.
- Key symbols/config: persistent `ZSTD_DCtx* dctx`, reusable output buffer `rBuf`, and `LLVMFuzzerTestOneInput()` calling `ZSTD_decompressBegin()` then `ZSTD_decompressBlock()`.
- Dependencies/integration: uses `FUZZ_dataProducer` only to randomize zero-size allocation behavior in `FUZZ_malloc_rand()`, and depends on static-linking-only zstd block APIs.
- Risks/study notes: return values are intentionally ignored; the target is asserting “must not crash,” not semantic correctness.

## `sources/mold/third-party/zstd/tests/fuzz/block_round_trip.c`
- Purpose: fuzz target for compressing one raw block and immediately decompressing it, asserting size/data round-trip.
- Key symbols/config: `roundTripTest()`, persistent `cctx`/`dctx`, reusable `cBuf`/`rBuf`, and optional third-party sequence-producer hooks via `FUZZ_SEQ_PROD_SETUP/TEARDOWN`.
- Dependencies/integration: uses `ZSTD_compressBegin_advanced()` + `ZSTD_compressBlock()` and `ZSTD_decompressBlock()`, plus fuzz helpers and parameter generation infrastructure.
- Risks/study notes: treats `ZSTD_compressBlock()` returning `0` as incompressible/raw and copies the input through manually; input is capped to `ZSTD_BLOCKSIZE_MAX`, so it exercises block semantics rather than full-frame behavior.

## `sources/mold/third-party/zstd/tests/fuzz/decompress_cross_format.c`
- Purpose: validates equivalence between standard zstd frames and “magicless” frames for one-shot and streaming decompression.
- Key symbols/config: builds `standardSrc` by prefixing `ZSTD_MAGICNUMBER`, truncates to one frame with `ZSTD_findFrameCompressedSize()`, then toggles `ZSTD_d_format` between `ZSTD_f_zstd1` and `ZSTD_f_zstd1_magicless`.
- Dependencies/integration: depends on `ZSTD_DCtx_setParameter()` format control and shared fuzz infra for buffer sizing.
- Risks/study notes: comment explicitly assumes little-endian when copying the magic number into bytes; “magicless accepts => standard accepts” is marked in-code as a nice-to-have invariant, so it may be the more fragile side of the check.

## `sources/mold/third-party/zstd/tests/fuzz/decompress_dstSize_tooSmall.c`
- Purpose: property test ensuring decompression of a valid frame into an undersized destination yields `ZSTD_error_dstSize_tooSmall`.
- Key symbols/config: compresses with `ZSTD_compressCCtx()`, then decompresses with `ZSTD_decompressDCtx()` and checks `ZSTD_getErrorCode()`.
- Dependencies/integration: uses fuzz producer to choose a too-small `rBufSize`, and optional third-party sequence-producer hooks for compression-side variation.
- Risks/study notes: empty input is a special case and expects success with size `0`; otherwise the test is very strict about the exact error code, which makes it a good regression sentinel for decoder error classification.

## `sources/mold/third-party/zstd/tests/fuzz/dictionary_decompress.c`
- Purpose: crash-only fuzz target for dictionary-based decompression APIs.
- Key symbols/config: trains a `FUZZ_dict_t`, optionally materializes a `ZSTD_DDict`, otherwise loads or references the dictionary/prefix directly on `dctx`, then decompresses arbitrary input into a random-sized buffer.
- Dependencies/integration: relies on `FUZZ_train()`/`zstd_helpers.h` and advanced dictionary/prefix APIs such as `ZSTD_DCtx_loadDictionary_advanced()` and `ZSTD_DCtx_refPrefix_advanced()`.
- Risks/study notes: it does not verify output correctness, only decoder robustness; dictionary bytes are derived from the fuzz input prefix, but the compressed input itself is not constrained to match that dictionary.

## `sources/mold/third-party/zstd/tests/fuzz/dictionary_loader.c`
- Purpose: ensures that when compression succeeds with a given dictionary-loading mode/content type, decompression with the matching mode round-trips the original input.
- Key symbols/config: helper `compress()` and `decompress()` create fresh CCtx/DCtx per call; chooses between load-dictionary and ref-prefix paths, and between different `ZSTD_dictContentType_e` values.
- Dependencies/integration: leans on advanced dictionary APIs and fuzz helpers; no persistent global contexts here, unlike many other fuzzers.
- Risks/study notes: `ZSTD_dictLoadMethod_e const dlm = size = FUZZ_dataProducer_uint32Range(...)` is compact but confusing because it mutates `size` while initializing `dlm`. The test explicitly asserts raw-content dictionaries must always compress successfully.

## `sources/mold/third-party/zstd/tests/fuzz/dictionary_round_trip.c`
- Purpose: dictionary-aware round-trip fuzzer with extra determinism checks across repeated compression.
- Key symbols/config: `roundTripTest()` has two branches: a simple `ZSTD_compress_usingDict()` path and a randomized `ZSTD_compress2()` path with advanced parameters, prefix/dictionary selection, and repeated XXH64 hash comparison of compressed output.
- Dependencies/integration: uses trained dictionaries from `FUZZ_train()`, randomized parameterization from `FUZZ_setRandomParameters()`, and advanced load/ref-prefix APIs on both CCtx and DCtx.
- Risks/study notes: producer state is rolled back only in the advanced-compression path to reproduce the same parameter stream for the determinism check; this is subtle and worth tracing when changing fuzz parameter consumption.

## `sources/mold/third-party/zstd/tests/fuzz/dictionary_stream_round_trip.c`
- Purpose: streaming-compression round-trip fuzzer with dictionaries/prefixes and randomized chunk boundaries and stream actions.
- Key symbols/config: `makeOutBuffer()`, `makeInBuffer()`, `compress()`, global reusable buffers/contexts, and random use of `ZSTD_e_continue`, `ZSTD_e_flush`, and `ZSTD_e_end`.
- Dependencies/integration: uses advanced CCtx/DCtx dictionary APIs and fuzz-generated parameters; disables checksum to permit smaller-than-`compressBound()` outputs.
- Risks/study notes: worst-case output allocation is large (`ZSTD_compressBound(size) * 15`) because repeated flush/end actions can inflate output; compressor resets mid-loop when a frame ends, so multi-frame behavior is part of what this target explores.

## `sources/mold/third-party/zstd/tests/fuzz/fse_read_ncount.c`
- Purpose: property test for FSE normalized-count serialization/deserialization.
- Key symbols/config: random `tableLog`/`maxSymbolValue`, synthesized `ncount[]` whose weights sum to `1 << tableLog`, `FSE_writeNCount()`, and `FSE_readNCount()`.
- Dependencies/integration: uses `fse.h` directly plus fuzz helpers; adds random trailing garbage after the encoded stream to verify exact consumed size.
- Risks/study notes: correctness hinges on manually preserving the FSE normalization invariant; fixed `BYTE data[512]` is guarded by `FSE_NCountWriteBound()` assertions.

## `sources/mold/third-party/zstd/tests/fuzz/fuzz.h`
- Purpose: shared fuzzer interface header and central documentation for compile-time fuzzing knobs.
- Key symbols/config: documents `STATEFUL_FUZZING`, `DEBUGLEVEL`, `MEM_FORCE_MEMORY_ACCESS`, `FUZZING_BUILD_MODE_UNSAFE_FOR_PRODUCTION`, and `FUZZ_THIRD_PARTY_SEQ_PROD`; declares `LLVMFuzzerTestOneInput()`.
- Dependencies/integration: lightweight common header pulled in by fuzz helpers and targets.
- Risks/study notes: this file is mostly policy/documentation; actual flag plumbing lives in `fuzz.py` and the Makefile.

## `sources/mold/third-party/zstd/tests/fuzz/fuzz.py`
- Purpose: Python CLI for fuzz build/run workflows: build, libFuzzer, AFL, regression, corpus generation, minimization, zipping, and target listing.
- Key symbols/config: `TARGET_INFO`, environment-derived tool paths, parser helpers, sanitizer-flag inference, `build()`, `libfuzzer()`, `afl()`, `regression()`, `gen()`, `minimize()`, `zip_cmd()`.
- Dependencies/integration: shells out to `make`, fuzz binaries, `decodecorpus`, `zstd`, `zip`, `wget/curl`; maps each fuzz target to expected input kind and frame kind for corpus generation.
- Risks/study notes: `gen()`’s docstring says it prepends RNG seed bytes, but the implementation only copies sample bytes; the computed `number` override for dictionary targets is unused when invoking `decodecorpus`. Build mode always runs `make clean` first, so it is intentionally destructive to the local fuzz build directory.

## `sources/mold/third-party/zstd/tests/fuzz/fuzz_data_producer.c`
- Purpose: deterministic byte-consumption utility for turning fuzzer input into bounded integers and for splitting the input into control bytes vs payload bytes.
- Key symbols/config: opaque `FUZZ_dataProducer_t`, `FUZZ_dataProducer_uint32Range()`, `FUZZ_dataProducer_int32Range()`, `remainingBytes()`, `rollBack()`, `contract()`, `reserveDataPrefix()`.
- Dependencies/integration: used pervasively across fuzz targets to derive parameters while preserving some tail bytes as the actual tested payload.
- Risks/study notes: values are read from the end of the buffer, not the front; once the producer is empty, range APIs collapse to the minimum value, which biases late-stage choices toward defaults.

## `sources/mold/third-party/zstd/tests/fuzz/fuzz_data_producer.h`
- Purpose: public header for the fuzz data producer abstraction.
- Key symbols/config: declares lifecycle, integer-generation, rollback, contraction, and prefix-reservation APIs; comments document the “read from the end” model.
- Dependencies/integration: included by fuzz helpers and essentially every target.
- Risks/study notes: the semantics of `contract()` and `reserveDataPrefix()` are easy to misread; they discard a prefix and keep only the last `N` bytes as active producer state.

## `sources/mold/third-party/zstd/tests/fuzz/fuzz_helpers.c`
- Purpose: small shared utilities for allocation and safe comparison in fuzz targets.
- Key symbols/config: `FUZZ_malloc()`, `FUZZ_malloc_rand()`, `FUZZ_memcmp()`.
- Dependencies/integration: depends on `fuzz_helpers.h` and therefore on the assert macros / data producer types used across the fuzz suite.
- Risks/study notes: `FUZZ_malloc_rand()` claims to return a random pointer for zero-sized allocations, but the random value is discarded and `ptr` remains `0`, so it effectively returns `NULL` on the zero-size path.

## `sources/mold/third-party/zstd/tests/fuzz/fuzz_helpers.h`
- Purpose: foundational fuzzing header with assertion macros, inline portability macro, and helper declarations.
- Key symbols/config: `FUZZ_ASSERT_MSG`, `FUZZ_ASSERT`, `FUZZ_ZASSERT`, `FUZZ_STATIC`, plus `MIN`/`MAX`.
- Dependencies/integration: includes `debug.h`, `fuzz.h`, `xxhash.h`, `zstd.h`, and `fuzz_data_producer.h`; almost every fuzz target builds on this layer.
- Risks/study notes: assertions abort immediately and are always enabled, so these helpers intentionally turn semantic mismatches into hard failures.

## `sources/mold/third-party/zstd/tests/fuzz/fuzz_third_party_seq_prod.h`
- Purpose: extension contract for fuzzing third-party sequence producer plugins inside the existing fuzz harness.
- Key symbols/config: lifecycle APIs `FUZZ_seqProdSetup()`, `FUZZ_seqProdTearDown()`, `FUZZ_createSeqProdState()`, `FUZZ_freeSeqProdState()`, producer callback `FUZZ_thirdPartySeqProd()`, and gating macros `FUZZ_SEQ_PROD_SETUP/TEARDOWN`.
- Dependencies/integration: activated only when `FUZZ_THIRD_PARTY_SEQ_PROD` is defined and when a custom object file is passed into the build.
- Risks/study notes: the shared state object is explicitly single-threaded per testcase; the header notes that this approach may need redesign if fuzzing multithreaded sequence-producer paths later.

## `sources/mold/third-party/zstd/tests/fuzz/generate_sequences.c`
- Purpose: fuzz target for `ZSTD_generateSequences()`, with follow-up validation that the generated sequences can be recompressed and decompressed correctly.
- Key symbols/config: `testRoundTrip()`, random `seqsCapacity`, `ZSTD_sequenceBound()`, `ZSTD_generateSequences()`, `ZSTD_compressSequences()`, `ZSTD_mergeBlockDelimiters()`.
- Dependencies/integration: uses `FUZZ_setRandomParameters()` to vary CCtx settings and explicitly toggles `ZSTD_c_blockDelimiters` to test both explicit and merged-sequence forms.
- Risks/study notes: only `ZSTD_error_dstSize_tooSmall` is tolerated on sequence generation failure, and only when the chosen capacity is below `ZSTD_sequenceBound(size)`; otherwise success must round-trip exactly.

## `sources/mold/third-party/zstd/tests/fuzz/huf_decompress.c`
- Purpose: crash-only fuzzer for HUF table parsing and decompression.
- Key symbols/config: randomizes X1/X2 table readers, 1X/4X decoders, and HUF flags including BMI2, optimal depth, repeat preference, and asm/fast-path disable flags.
- Dependencies/integration: uses internal/common HUF and CPU headers (`common/huf.h`, `common/cpu.h`) rather than the zstd frame API.
- Risks/study notes: this target intentionally does not verify decoded output; it exists to shake parser/decoder robustness across flag combinations and random destination sizes.

## `sources/mold/third-party/zstd/tests/fuzz/huf_round_trip.c`
- Purpose: HUF property fuzzer that builds a Huffman table from the input, compresses with it, and verifies decompression round-trips.
- Key symbols/config: `adjustTableLog()`, histogram via `HIST_count()`, `HUF_buildCTable_wksp()`, `HUF_writeCTable_wksp()`, `HUF_readDTableX1/X2_wksp()`, and 1X/4X encode/decode paths.
- Dependencies/integration: depends on internal HUF/HIST/BMI2 helpers and fuzz producer flags; caps payload size to 256 KiB to limit work.
- Risks/study notes: RLE and size-`<=1` inputs are skipped early, so this target is focused on nontrivial Huffman-table cases. X2 table parsing falls back to X1 when it hits `ZSTD_error_tableLog_tooLarge`, which is deliberate compatibility coverage.
