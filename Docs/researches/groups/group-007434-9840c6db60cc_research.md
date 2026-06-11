## `sources/mold/third-party/zstd/contrib/linux-kernel/test/test.c`
- Purpose: self-test for the Linux-kernel zstd wrapper API, exercising compression, decompression, streaming, workspace sizing, level bounds, and stack usage expectations.
- Important symbols/deps: `CONTROL()` abort-based assertion macro; `test_btrfs()` validates stream APIs and `windowLog <= 17`; `test_decompress_unzstd()` covers one-shot `cctx`/`dctx`; `test_stack_usage()` probes stack footprint via `set_stack()` / `fill_stack()` / `check_stack()`. Depends entirely on `<linux/zstd.h>`.
- Risks/study notes: `g_stack` points at an expired stack array after `set_stack()`, so the stack probe is intentionally non-portable/UB-ish and only meaningful in this test environment. The test also hardcodes kernel-facing expectations like max clevel `22` and stack budget `<= 2560`, so ABI changes in upstream zstd wrappers can break it.

## `sources/mold/third-party/zstd/contrib/linux-kernel/zstd_common_module.c`
- Purpose: Linux kernel module exporting zstd common/error/Huffman/FSE symbols shared by compressor and decompressor modules.
- Important symbols/deps: exports `FSE_readNCount`, `HUF_readStats`, `HUF_readStats_wksp`, `ZSTD_isError`, `ZSTD_getErrorName`, `ZSTD_getErrorCode`; includes internal zstd headers plus `<linux/module.h>`.
- Risks/study notes: this is ABI surface for other kernel modules, so symbol naming and licensing (`EXPORT_SYMBOL_GPL`, `MODULE_LICENSE("Dual BSD/GPL")`) matter. `#undef ZSTD_isError` is required because upstream internal headers may macro-define it.

## `sources/mold/third-party/zstd/contrib/linux-kernel/zstd_compress_module.c`
- Purpose: kernel-facing compression shim translating the older Linux zstd API into current upstream `ZSTD_*` APIs and exporting the result as a module.
- Important symbols/deps: `zstd_cctx_init()` maps `zstd_parameters` into `ZSTD_CCtx_setParameter()` calls; exports clevel helpers, workspace estimators, static-context initializers, stream APIs, and external-sequence-producer helpers. Uses `common/zstd_internal.h`, `common/zstd_deps.h`, and `compress/zstd_compress_internal.h`.
- Risks/study notes: `pledged_src_size == 0` is translated to `ZSTD_CONTENTSIZE_UNKNOWN`, preserving legacy Linux semantics. Workspace estimation for external sequence producers is synthetic via `dummy_external_sequence_producer()`, so users must understand it is capacity planning only, not functional production logic.

## `sources/mold/third-party/zstd/contrib/linux-kernel/zstd_decompress_module.c`
- Purpose: kernel-facing decompression/error wrapper module exporting static-context and streaming decompression entrypoints.
- Important symbols/deps: wraps `ZSTD_isError`, `ZSTD_getErrorCode`, `ZSTD_getErrorName`, DCtx/DStream workspace estimators and initializers, streaming decode, and frame header/size helpers. Depends on `<linux/zstd.h>` plus `common/zstd_deps.h`.
- Risks/study notes: `zstd_init_dstream()` ignores `max_window_size` at init time and relies on the caller having sized the workspace correctly via `zstd_dstream_workspace_bound()`. This preserves the old API shape but hides the fact that the runtime initializer itself does not enforce the limit.

## `sources/mold/third-party/zstd/contrib/linux-kernel/zstd_deps.h`
- Purpose: libc-substitution layer for building zstd inside the Linux kernel or other no-libc environments.
- Important symbols/deps: defines `ZSTD_memcpy/memmove/memset` via compiler builtins; optional blocks provide fail-only malloc hooks, `ZSTD_div64()`, `assert()` via `WARN_ON`, debug printing via `pr_debug`, and `intptr_t` support gating.
- Risks/study notes: allocation macros intentionally return `NULL`, forcing static/custom allocation paths. Behavior is controlled by upstream `ZSTD_DEPS_NEED_*` feature macros, so build configuration determines which compatibility pieces are active.

## `sources/mold/third-party/zstd/contrib/match_finders/zstd_edist.c`
- Purpose: experimental edit-distance-based match finder that generates `ZSTD_Sequence` entries by diffing a dictionary against source bytes.
- Important symbols/deps: recursive Myers-style core in `ZSTD_eDist_diag()` / `ZSTD_eDist_compare()`; heuristics keyed by `ZSTD_EDIST_SNAKE_*` and `ZSTD_EDIST_EXPENSIVE_THRESH`; post-processing in `ZSTD_eDist_combineMatches()` and `ZSTD_eDist_convertMatchesToSequences()`. Depends on `zstd_edist.h`, `mem.h`, `qsort`, and zstd custom allocators.
- Risks/study notes: heavy recursion and O(ND)-style worst cases make it unsuitable for large inputs; comments explicitly say it underperformed real zstd match finding. `useHeuristics` is accepted by the public API but ignored at the entrypoint, since `ZSTD_eDist_genSequences()` hardcodes `1` in the call to `ZSTD_eDist_compare()`.

## `sources/mold/third-party/zstd/contrib/match_finders/zstd_edist.h`
- Purpose: public header for the experimental edit-distance sequence generator, with substantial rationale about patching/similar-file use cases.
- Important symbols/deps: exposes only `ZSTD_eDist_genSequences()` and includes `zstd_internal.h` for `ZSTD_Sequence`.
- Risks/study notes: the header is explicit that this contrib path is exploratory and generally worse than normal zstd for large similar files. It is useful mainly as algorithm documentation and an alternate sequence source, not as a mature fast path.

## `sources/mold/third-party/zstd/contrib/premake/premake4.lua`
- Purpose: minimal example showing how to consume `zstd.lua` from GENie/premake.
- Important symbols/deps: `dofile('zstd.lua')`, defines solution `example`, configs `Debug/Release`, and calls `project_zstd('../../lib/')`.
- Risks/study notes: no project-specific knobs here; it is a tiny integration sample. Actual build behavior lives in `zstd.lua`.

## `sources/mold/third-party/zstd/contrib/premake/zstd.lua`
- Purpose: premake helper that recreates the library Makefile’s source-selection behavior as a `project_zstd()` function.
- Important symbols/deps: parameters gate `compression`, `decompression`, `deprecated`, `dictbuilder`, `legacy`; sets up a `StaticLib` project, source globs, include paths, and defines `XXH_NAMESPACE=ZSTD_` and `ZSTD_LEGACY_SUPPORT=<n>`.
- Risks/study notes: feature toggles cascade, e.g. disabling compression also disables dictbuilder/deprecated, and disabling decompression zeroes legacy support. Legacy file selection is partial and version-indexed, so consumers need to understand the `legacy >= 8` mapping to `zstd_v0*` filenames.

## `sources/mold/third-party/zstd/contrib/pzstd/ErrorHolder.h`
- Purpose: cross-thread error latch for the pzstd pipeline, allowing exactly one error message to win and trigger graceful shutdown.
- Important symbols/deps: `std::atomic<bool> error_`, `setError()`, `check()`, `getError()`; no external pzstd deps.
- Risks/study notes: `message_` is not independently synchronized, relying on the single-winner pattern and later observation after the atomic flag trips. `getError()` clears `error_`, so repeated consumers must coordinate or they can lose the stored message.

## `sources/mold/third-party/zstd/contrib/pzstd/Logging.h`
- Purpose: lightweight thread-safe logger with leveled printing and throttled progress updates.
- Important symbols/deps: log levels `kLogError..kLogVerbose`; `Logger::operator()` for plain logs, `update()` for rate-limited carriage-return progress, `clear()` to erase the progress line. Uses `std::mutex`, `FILE*`, and `std::chrono`.
- Risks/study notes: the file as shown uses `std::chrono` without including `<chrono>`, so it relies on transitive includes elsewhere. Progress output is terminal-style, not structured logging.

## `sources/mold/third-party/zstd/contrib/pzstd/Makefile`
- Purpose: standalone build/test/install logic for the deprecated `pzstd` parallel frontend and its gtest-based unit tests.
- Important symbols/deps: builds `pzstd` against `../../lib/libzstd.a` and `../../programs`; supports `debug`, `asan`, `tsan`, `ubsan`, 32-bit variants, googletest bootstrap via `git clone`, and round-trip tests. Uses generated `.d` dependency files.
- Risks/study notes: test builds fetch googletest from the network at build time, which is brittle for hermetic/offline builds. The project opts into deprecated zstd APIs and suppresses warnings accordingly.

## `sources/mold/third-party/zstd/contrib/pzstd/Options.cpp`
- Purpose: CLI parser and policy engine for pzstd behavior.
- Important symbols/deps: `Options::parse()`, `defaultNumThreads()`, `usage()`, `getArgument()`, compression-level parsing, stdin/stdout handling, recursive expansion through `UTIL_createExpandedFNT()`, symlink filtering via `UTIL_isLink()`. Depends on zstd version/level APIs, `util.h`, and `ScopeGuard`.
- Risks/study notes: many options intentionally fail as unsupported (`--dictID`, sparse mode, benchmark flags, dictionary options). `-f` also implies follow-links and console-output forcing; verbosity auto-downgrades in pipe/multi-file modes, which affects interactive overwrite prompts and output behavior.

## `sources/mold/third-party/zstd/contrib/pzstd/Options.h`
- Purpose: declaration of pzstd runtime options plus parameter derivation logic.
- Important symbols/deps: `Options` fields capture threading, window cap, compression level, IO targets, overwrite/keep, checksum, verbosity; `determineParameters()` uses `ZSTD_getParams()` and `ZSTD_adjustCParams()`. Enables `ZSTD_STATIC_LINKING_ONLY` and disables deprecation warnings around `zstd.h`.
- Risks/study notes: `determineParameters()` zeroes `contentSizeFlag`, meaning pzstd deliberately omits known content size in output frames. `maxWindowLog` clamps parameters after level selection, which can materially change compression behavior.

## `sources/mold/third-party/zstd/contrib/pzstd/Pzstd.cpp`
- Purpose: main pzstd execution pipeline, implementing parallel chunk compression, parallel frame decompression, ordered output writing, and file IO policy.
- Important symbols/deps: `pzstdMain()`, `handleOneInput()`, `asyncCompressChunks()`, `asyncDecompressFrames()`, `writeFile()`, plus buffer adapters `makeZstdInBuffer()` / `makeZstdOutBuffer()` / `advance()` / `split()`. Depends on `SharedState`, `SkippableFrame`, filesystem helpers, `ThreadPool`, `WorkQueue`, and zstd streaming APIs.
- Risks/study notes: compression splits input into independent frames sized as `1 << (windowLog + 2)`, trading ratio for parallelism; output ordering is preserved by queue-of-queues. Decompression falls back to serial behavior when the custom skippable prelude is absent, and overwrite prompting uses `getchar()`, so non-interactive use depends on verbosity and flags being set correctly.

## `sources/mold/third-party/zstd/contrib/pzstd/Pzstd.h`
- Purpose: public/internal interface for the pzstd engine and shared runtime state.
- Important symbols/deps: `SharedState` owns `Logger`, `ErrorHolder`, and either a `ResourcePool<ZSTD_CStream>` or `ResourcePool<ZSTD_DStream>` depending on mode; declarations for `pzstdMain()`, `asyncCompressChunks()`, `asyncDecompressFrames()`, and `writeFile()`.
- Risks/study notes: resource-pool factory lambdas capture `this`, so pool lifetime must stay within `SharedState`; destructor explicitly resets pools first for that reason. The code depends on deprecated static-linking-only zstd stream init APIs.

## `sources/mold/third-party/zstd/contrib/pzstd/SkippableFrame.cpp`
- Purpose: implementation of pzstd’s 12-byte per-frame metadata header carrying the size of the following compressed frame.
- Important symbols/deps: constructor writes little-endian fields with `MEM_writeLE32`; `tryRead()` validates magic number and payload-size field before returning frame size. Depends on `mem.h` and `ByteRange`.
- Risks/study notes: this is pzstd-specific framing, not generic zstd framing. Readers that do not understand the skippable marker must ignore it or fall back to non-parallel decode.

## `sources/mold/third-party/zstd/contrib/pzstd/SkippableFrame.h`
- Purpose: declaration and format documentation for the pzstd skippable-frame prelude.
- Important symbols/deps: constants `kSize=12`, magic `0x184D2A50`, `kFrameContentsSize=4`; methods `tryRead()`, `data()`, `frameSize()`.
- Risks/study notes: frame size is stored in 32 bits, so extremely large compressed chunks are unsupported by this scheme. The format is designed purely to recover frame boundaries for parallel decompression.

## `sources/mold/third-party/zstd/contrib/pzstd/main.cpp`
- Purpose: thin CLI entrypoint delegating to `Options::parse()` and `pzstdMain()`.
- Important symbols/deps: `Options::Status` switch maps parse failures/messages to shell exit codes.
- Risks/study notes: almost all behavior lives in `Options` and `Pzstd`; this file is only wiring.

## `sources/mold/third-party/zstd/contrib/pzstd/test/OptionsTest.cpp`
- Purpose: unit coverage for CLI parsing semantics and derived output naming.
- Important symbols/deps: defines `operator==` and stream printer for `Options`; tests valid/invalid combinations, verbosity interactions, test mode, checksum flags, stdin defaults, and unsupported argument handling. Uses gtest.
- Risks/study notes: these tests encode the intended CLI contract very explicitly, including edge cases like `--` handling and multi-file verbosity lowering. They are the best spec for parser behavior visible in this subset.

## `sources/mold/third-party/zstd/contrib/pzstd/test/PzstdTest.cpp`
- Purpose: round-trip tests for real pzstd compression/decompression across random small, large, huge, and highly compressible inputs.
- Important symbols/deps: uses `RDG_genBuffer`, `roundTrip()`, temp files, and randomized seeds; covers thread counts and compression levels.
- Risks/study notes: uses `std::tmpnam`, which is insecure/racy by modern standards but common in old tests. The extremely large test is disabled except for manual stress use.

## `sources/mold/third-party/zstd/contrib/pzstd/test/RoundTrip.h`
- Purpose: shared test helpers for compress-then-decompress validation.
- Important symbols/deps: `check()` byte-compares two files in 1 KiB chunks; `roundTrip()` mutates an `Options` object to run `pzstdMain()` twice with temp filenames.
- Risks/study notes: `roundTrip()` mutates the caller’s `Options`, so tests must treat it as destructive. It also uses `tmpnam`, with the same temp-file caveat.

## `sources/mold/third-party/zstd/contrib/pzstd/test/RoundTripTest.cpp`
- Purpose: long randomized standalone stress harness repeatedly generating files/options and demanding successful pzstd round trips.
- Important symbols/deps: `generateInputFile()`, `generateOptions()`, `roundTrip()`, progress logging, 10,000 outer iterations with 10 option variants each.
- Risks/study notes: this is not a gtest unit; it is a custom executable returning `1` on first failure. It is broad fuzz-style coverage for concurrency/parameter combinations rather than precise behavioral assertions.

## `sources/mold/third-party/zstd/contrib/pzstd/utils/Buffer.h`
- Purpose: shared-ownership byte buffer abstraction supporting zero-copy slicing for pipeline stages.
- Important symbols/deps: `Buffer` wraps `std::shared_ptr<unsigned char>` plus `MutableByteRange`; methods `splitAt()`, `advance()`, `subtract()`, `range()`, `data()`, `size()`.
- Risks/study notes: split buffers alias the same underlying storage, so callers must respect lifetime and mutation semantics. It is central to avoiding extra copies in the pzstd queue pipeline.

## `sources/mold/third-party/zstd/contrib/pzstd/utils/FileSystem.h`
- Purpose: small `std::filesystem`-like compatibility shim for file status, directory checks, and file size.
- Important symbols/deps: `status()`, `is_regular_file()`, `is_directory()`, `file_size()`, plus platform-specific `file_status` typedef.
- Risks/study notes: regular-file checks are enforced before `file_size()` succeeds, so non-regular inputs surface as `ENOTSUP`. This is enough for pzstd’s limited IO policy without depending on C++17 filesystem.

## `sources/mold/third-party/zstd/contrib/pzstd/utils/Likely.h`
- Purpose: branch prediction hint macros.
- Important symbols/deps: `LIKELY(x)` / `UNLIKELY(x)` map to `__builtin_expect` on GCC >= 4, otherwise identity.
- Risks/study notes: trivial helper, used mainly in `Range` bounds checks.

## `sources/mold/third-party/zstd/contrib/pzstd/utils/Portability.h`
- Purpose: tiny portability header clearing Windows `min`/`max` macros and including `<algorithm>`.
- Important symbols/deps: `#undef min` / `#undef max`.
- Risks/study notes: important for template code like `Range` that relies on `std::min`.

## `sources/mold/third-party/zstd/contrib/pzstd/utils/Range.h`
- Purpose: compact range/span-like template copied from Folly, used pervasively for byte/string slices.
- Important symbols/deps: `Range<Iter>`, constructors for iterator pairs, char pointers, and `std::string`; mutation helpers `advance()`, `subtract()`, `subpiece()`; typedefs `ByteRange`, `MutableByteRange`, `StringPiece`.
- Risks/study notes: out-of-range mutations throw `std::out_of_range`, unlike raw-pointer code elsewhere. It is foundational for buffer slicing and custom seekable frame parsing.

## `sources/mold/third-party/zstd/contrib/pzstd/utils/ResourcePool.h`
- Purpose: reusable thread-safe pool for mutable resources like zstd stream contexts.
- Important symbols/deps: templated `ResourcePool<T>`, `Factory`, `Free`, `UniquePtr`, and returning resources via custom deleter.
- Risks/study notes: pool lifetime must exceed all checked-out resources, enforced only by convention plus `assert(inUse_ == 0)` in the destructor. It recycles objects without resetting them, so callers must reinitialize before reuse.

## `sources/mold/third-party/zstd/contrib/pzstd/utils/ScopeGuard.h`
- Purpose: simple dismissible RAII cleanup helper.
- Important symbols/deps: `ScopeGuard<Function>` and `makeScopeGuard()`.
- Risks/study notes: destructor is `noexcept` but executes arbitrary user code, so throwing cleanup lambdas would be problematic. This helper is heavily used to ensure queue/file cleanup in pzstd.

## `sources/mold/third-party/zstd/contrib/pzstd/utils/ThreadPool.h`
- Purpose: minimal FIFO worker pool built on `WorkQueue<std::function<void()>>`.
- Important symbols/deps: constructor spawns `numThreads` workers; destructor calls `tasks_.finish()` then joins; `add()` pushes jobs.
- Risks/study notes: jobs cannot be move-only because they are type-erased as `std::function<void()>`. Shutdown semantics allow pending queued jobs to finish, but tasks added after/during teardown are dropped via queue `finish()` behavior.

## `sources/mold/third-party/zstd/contrib/pzstd/utils/WorkQueue.h`
- Purpose: blocking thread-safe work queue plus a `BufferWorkQueue` wrapper that tracks buffered byte count.
- Important symbols/deps: `push()`, `pop()`, `setMaxSize()`, `finish()`, `waitUntilFinished()`; `BufferWorkQueue::size()` waits for `finish()` then reports total queued bytes.
- Risks/study notes: `finish()` is symmetric for producers and consumers, so once called, later `push()`s fail and later `pop()`s drain to empty. Bounded queue behavior is central to pzstd’s memory throttling when serial decompression fallback is triggered.

## `sources/mold/third-party/zstd/contrib/pzstd/utils/test/BufferTest.cpp`
- Purpose: sanity tests for `Buffer` ownership transfer and slicing behavior.
- Important symbols/deps: checks move semantics, shared ownership counts, `splitAt()`, `advance()`, and `subtract()`.
- Risks/study notes: the tests confirm moved-from `Buffer` objects still report the original range state under defaulted move semantics, which is slightly surprising and worth remembering when reading callers.

## `sources/mold/third-party/zstd/contrib/pzstd/utils/test/RangeTest.cpp`
- Purpose: basic regression tests for `Range` constructors and mutation helpers.
- Important symbols/deps: validates construction from iterators, raw pointers, `std::string`, and C strings; tests `subpiece()`, `advance()`, `subtract()`.
- Risks/study notes: mostly a sanity net for the copied Folly code, not deep semantic coverage.

## `sources/mold/third-party/zstd/contrib/pzstd/utils/test/ResourcePoolTest.cpp`
- Purpose: tests resource reuse and thread safety of `ResourcePool`.
- Important symbols/deps: `FullTest` checks resource recycling and mutation persistence; `ThreadSafe` uses two threads to contend on the pool.
- Risks/study notes: expectations allow pool creation count to vary under concurrency, reflecting nondeterministic resource reuse timing.

## `sources/mold/third-party/zstd/contrib/pzstd/utils/test/ScopeGuardTest.cpp`
- Purpose: tiny unit tests for `ScopeGuard` dismissal and execution.
- Important symbols/deps: verifies dismissed guard suppresses action and non-dismissed guard runs it.
- Risks/study notes: straightforward correctness check for a utility heavily relied on by IO and queue cleanup paths.

## `sources/mold/third-party/zstd/contrib/pzstd/utils/test/ThreadPoolTest.cpp`
- Purpose: tests thread-pool ordering, completion-on-destruction, and behavior when a task adds work during shutdown.
- Important symbols/deps: single-thread FIFO ordering check; multi-thread completion count; `AddJobWhileJoining` asserts a late-added task does not execute.
- Risks/study notes: the last test documents an important shutdown contract: tasks enqueued after `finish()` may be silently discarded.

## `sources/mold/third-party/zstd/contrib/pzstd/utils/test/WorkQueueTest.cpp`
- Purpose: concurrency and bounded-capacity coverage for `WorkQueue` and `BufferWorkQueue`.
- Important symbols/deps: exercises SPSC/SPMC/MPMC patterns, `finish()`, blocked pushers, `setMaxSize()`, move-only push failure semantics, and byte-size accounting.
- Risks/study notes: some tests use `sleep_for(1s)` to force scheduling states, so they are timing-sensitive and coarse-grained. They still encode the intended blocking/unblocking contract well.

## `sources/mold/third-party/zstd/contrib/recovery/Makefile`
- Purpose: build script for the `recover_directory` utility against `libzstd.a` and program helpers.
- Important symbols/deps: strong warning set, `ZSTDLIBDIR`/`PROGRAMDIR` overrides, target `recover_directory`, and clean rule.
- Risks/study notes: simple standalone tool build; no tests or install targets shown.

## `sources/mold/third-party/zstd/contrib/recovery/recover_directory.c`
- Purpose: utility to split a concatenation of zstd frames into separate recovered files, intended for archives such as `zstd -r`.
- Important symbols/deps: `readFile()` scans the entire input using `ZSTD_findFrameCompressedSize()`, tracks `frames` and `maxFrameSize`; main loop resets one `ZSTD_DCtx` per recovered file and streams via `ZSTD_decompressStream()`.
- Risks/study notes: reads the entire compressed file into memory up front, which can be expensive for large archives. Output filenames are zero-padded using frame count width, and a single-frame input is treated as a usage error rather than a trivial pass-through.

## `sources/mold/third-party/zstd/contrib/seekable_format/examples/Makefile`
- Purpose: example build script for several seekable-format demos.
- Important symbols/deps: builds against `../zstdseek_compress.c`, `../zstdseek_decompress.c`, and `libzstd.a`; targets include sequential and parallel compression/decompression demos.
- Risks/study notes: assumes `libzstd.a` already builds from the sibling library tree. `parallel_*` link `-pthread`.

## `sources/mold/third-party/zstd/contrib/seekable_format/examples/parallel_compression.c`
- Purpose: demo showing how to compress file chunks independently in parallel and then assemble a seekable archive with an explicit seek table.
- Important symbols/deps: uses zstd thread pool `POOL_*`, per-job `compressFrame()`, `XXH64` checksums, `ZSTD_seekable_createFrameLog()`, `ZSTD_seekable_logFrame()`, and `ZSTD_seekable_writeSeekTable()`.
- Risks/study notes: synchronization is a busy-wait on `job.done` with sleeps, so it is simple but inefficient. Frame sizes are limited to what fits in 32-bit compressed-size fields.

## `sources/mold/third-party/zstd/contrib/seekable_format/examples/parallel_processing.c`
- Purpose: demo of parallel random-access processing over a seekable archive by summing bytes frame-by-frame.
- Important symbols/deps: each worker opens the file independently, initializes its own `ZSTD_seekable`, calls `ZSTD_seekable_decompressFrame()`, and accumulates a sum.
- Risks/study notes: again uses busy-wait completion flags. It demonstrates embarrassingly parallel frame work, not an optimized shared-reader design.

## `sources/mold/third-party/zstd/contrib/seekable_format/examples/seekable_compression.c`
- Purpose: sequential example of producing a seekable archive with the high-level seekable streaming API.
- Important symbols/deps: `ZSTD_seekable_createCStream()`, `ZSTD_seekable_initCStream()`, `ZSTD_seekable_compressStream()`, `ZSTD_seekable_endStream()`, frame-size CLI argument.
- Risks/study notes: `toRead` is driven by the API’s returned size hint, showing intended caller flow. Output filename is simply input plus `.zst`.

## `sources/mold/third-party/zstd/contrib/seekable_format/examples/seekable_decompression.c`
- Purpose: sequential example of decompressing a byte range from a seekable archive directly from a file.
- Important symbols/deps: `ZSTD_seekable_create()`, `ZSTD_seekable_initFile()`, repeated `ZSTD_seekable_decompress()` from `[START, END)`, output to `stdout`.
- Risks/study notes: this is offset-based random-access, not frame-based extraction. It exits on any zstd or IO error, so it is a demo, not a library wrapper.

## `sources/mold/third-party/zstd/contrib/seekable_format/examples/seekable_decompression_mem.c`
- Purpose: in-memory variant of the seekable decompression example.
- Important symbols/deps: reads the whole file into `buffIn`, then uses `ZSTD_seekable_initBuff()` and the same offset-based decompression loop.
- Risks/study notes: hardcodes `MAX_FILE_SIZE` at 8 MiB, explicitly “for demo purposes,” so it is not a general solution.

## `sources/mold/third-party/zstd/contrib/seekable_format/tests/Makefile`
- Purpose: build-and-run test harness for the seekable-format implementation.
- Important symbols/deps: builds `seekable_tests` against the contrib compressor/decompressor objects and `libzstd.a`, then executes it in `make test`.
- Risks/study notes: warning set is stricter than the examples. The test executable itself is the primary validation logic.

## `sources/mold/third-party/zstd/contrib/seekable_format/tests/seekable_tests.c`
- Purpose: unit/integration tests for the seekable format API, including corruption/non-hang regressions.
- Important symbols/deps: tests simple round-trip, seek table accessors, malformed small inputs, empty-string magic header, and repeated offset-based reads via `ZSTD_seekable_initAdvanced()` with custom buffered callbacks.
- Risks/study notes: the “does not hang” cases encode past bug regressions and are high-value study points for decompressor robustness. The custom callback test also checks that forward-only small reads do not reread unnecessary input.

## `sources/mold/third-party/zstd/contrib/seekable_format/zstd_seekable.h`
- Purpose: public API and format contract for seekable zstd archives, including high-level streaming, raw seek-table construction, decompression, and direct seek-table access.
- Important symbols/deps: declares `ZSTD_seekable_CStream`, `ZSTD_seekable`, `ZSTD_seekTable`, constants for footer size/magic/max frames/max frame size, compression/decompression entrypoints, and advanced callback-based IO.
- Risks/study notes: several limits are ABI-significant, especially `ZSTD_SEEKABLE_MAXFRAMES` and `ZSTD_SEEKABLE_MAX_FRAME_DECOMPRESSED_SIZE`. The header documents that decompression may retain state across adjacent reads for efficiency, which is important for callers issuing many nearby range requests.

## `sources/mold/third-party/zstd/contrib/seekable_format/zstdseek_compress.c`
- Purpose: implementation of seekable-format compression and raw seek-table serialization.
- Important symbols/deps: `ZSTD_frameLog` grows a vector of `{cSize,dSize,checksum}`; `ZSTD_seekable_CStream` wraps `ZSTD_CStream` plus frame accounting; `ZSTD_seekable_compressStream()` enforces `maxFrameSize`; `ZSTD_seekable_writeSeekTable()` serializes a skippable frame containing per-frame metadata and footer magic.
- Risks/study notes: the table writer is resumable across short output buffers via `seekTablePos`/`seekTableIndex`, which is important for true streaming. Checksums are truncated to low 32 bits of XXH64, matching the documented format.

## `sources/mold/third-party/zstd/contrib/seekable_format/zstdseek_decompress.c`
- Purpose: implementation of seekable-format table parsing, random-access decompression, and direct seek-table queries.
- Important symbols/deps: platform-specific large-file seeking support (`LONG_SEEK`), callback adapters for FILE and memory, `ZSTD_seekable_loadSeekTable()`, binary search in `ZSTD_seekTable_offsetToFrameIndex()`, and offset-based `ZSTD_seekable_decompress()`.
- Risks/study notes: stateful decompression reuses `ZSTD_DStream` and buffered input across consecutive reads for the same frame, which is the main performance feature. Robustness logic includes checksum verification, table validation, and a `ZSTD_SEEKABLE_NO_OUTPUT_PROGRESS_MAX` guard to avoid infinite loops on malformed input.

## `sources/mold/third-party/zstd/contrib/seqBench/Makefile`
- Purpose: build script for `seqBench`, a small sequence-generation/compression experiment.
- Important symbols/deps: compiles against `libzstd.a`, program helpers (`benchfn`, `timefn`, `datagen`, `util`), and `xxhash`.
- Risks/study notes: strong warning flags are enabled, but there are no tests or install rules. This is clearly an experimental developer tool.

## `sources/mold/third-party/zstd/contrib/seqBench/seqBench.c`
- Purpose: experimental tool that generates sequences from an input file, compresses using explicit sequence APIs, then validates by decompressing.
- Important symbols/deps: uses static-linking-only APIs `ZSTD_sequenceBound()`, `ZSTD_generateSequences()`, `ZSTD_CCtx_setParameter(..., ZSTD_c_blockDelimiters, ZSTD_sf_explicitBlockDelimiters)`, and `ZSTD_compressSequences()`.
- Risks/study notes: minimal error handling and no cleanup; it is a prototype. It passes `inBufSize` as output capacity to `ZSTD_compressSequences()`, which works only if the compressed output fits there; the separately allocated `compressBound`-sized `outBuf` makes the mismatch notable.

## `sources/mold/third-party/zstd/contrib/snap/snapcraft.yaml`
- Purpose: Snap packaging manifest for zstd CLI tools.
- Important symbols/deps: defines app entries for `zstd`, `zstdgrep`, `zstdless`; uses `plugin: make`; build dependency is `g++`; package metadata marks `grade: devel` and `confinement: devmode`.
- Risks/study notes: this is packaging config, not build logic for the library itself. `devmode` and `git` version indicate non-production packaging defaults.

## `sources/mold/third-party/zstd/examples/Makefile`
- Purpose: build and smoke-test harness for the standard zstd example programs.
- Important symbols/deps: targets simple/dictionary/streaming/multiple-file examples against `../lib/libzstd.a`; `make test` runs a scripted set of positive and negative cases.
- Risks/study notes: useful as executable documentation for core library APIs. It assumes a writable working directory and shell utilities like `cp`, `touch`, and `rm`.
