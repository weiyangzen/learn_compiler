## `sources/mold/third-party/zstd/tests/gzip/init.sh`
- Purpose: shared GNU-style shell test harness for gzip-compatible tests; sets up an isolated temp directory, shell portability shims, cleanup traps, diff/compare helpers, and PATH/executable aliasing.
- Important symbols/configuration: `Exit`, `warn_`/`fail_`/`skip_`, `returns_`, `compare`, `path_prepend_`, `setup_`, `mktempd_`, `create_exe_shims_`, `gl_shell_test_script_`, `MALLOC_PERTURB_`, `stderr_fileno_`, `EXEEXT`.
- Dependencies/integration: expects `srcdir/init.cfg` optionally, uses `diff`/`cmp`/`sed`/`mktemp`/`gzip`/`dd`/`tr`, and re-execs into a more capable shell when current `/bin/sh` is insufficient; every gzip test sources this and then runs inside a temp subdir.
- Risks/study notes: very portability-heavy and intentionally defensive; shell re-exec, alias-based `.exe` shims, and custom mktemp logic are the key mechanisms to understand first. Random-byte fallback uses system command entropy and gzip output, so failures can be host-specific.

## `sources/mold/third-party/zstd/tests/gzip/keep.sh`
- Purpose: regression test for `gzip --keep` during both compression and decompression.
- Important symbols/configuration: loops over `k in --keep ''`; uses `op='||'` vs `op='&&'` plus `eval` to assert whether source files remain or disappear; validates verbose `gzip -kv` output contains `created in.gz`.
- Dependencies/integration: relies on `init.sh` helpers, local `gzip` from `PATH`, and `compare` for round-trip content checks.
- Risks/study notes: the `eval`-based predicate is compact but brittle to shell quoting issues. Good file for understanding expected CLI semantics for source-retention behavior.

## `sources/mold/third-party/zstd/tests/gzip/list.sh`
- Purpose: checks `gzip -l/--list` behavior and output stability when piped.
- Important symbols/configuration: verifies `gzip -l in` fails on uncompressed input; compares direct `gzip -l in.gz >out1` with piped `gzip -l in.gz | cat >out2`.
- Dependencies/integration: depends on `init.sh`, `gzip`, `compare`.
- Risks/study notes: `fail` is never initialized to `0`, so `Exit $fail` depends on empty-argument shell behavior; that is a visible harness fragility. Otherwise this is a small CLI smoke test.

## `sources/mold/third-party/zstd/tests/gzip/memcpy-abuse.sh`
- Purpose: regression for an old inflate bug where overlapping regions were copied with `memcpy`.
- Important symbols/configuration: generates a >32 KiB patterned input with `printf wxy%032767d 0 | tee in | gzip > in.gz`; then `gzip -dc` must round-trip cleanly.
- Dependencies/integration: uses `init.sh`, `gzip`, `tee`, and `compare`.
- Risks/study notes: specifically targets decompressor correctness on back-reference overlap, so it is useful when tracing historic inflate bugs rather than general CLI behavior.

## `sources/mold/third-party/zstd/tests/gzip/mixed.sh`
- Purpose: regression for `gzip -cdf` handling of streams containing compressed and uncompressed segments.
- Important symbols/configuration: tests plain input, compressed+plain, and compressed+compressed concatenations; then stress-tests many input sizes including `32831..32833` and `131071..131073` around internal buffer boundaries.
- Dependencies/integration: uses shell pipelines with `gzip`, `compare`, and a manually built size list.
- Risks/study notes: one known-failing scenario is left commented out (“uncompressed input, followed by compressed data”), which documents an intentional coverage gap. Boundary sizes are the important part to study.

## `sources/mold/third-party/zstd/tests/gzip/null-suffix-clobber.sh`
- Purpose: regression that `gzip -d -S ''` must reject empty suffixes without deleting the input.
- Important symbols/configuration: feeds `yes` into `gzip ---presume-input-tty -d -S '' F.gz`; expects exact stderr `gzip: invalid suffix ''`, empty stdout, and preserved `F.gz`.
- Dependencies/integration: uses `init.sh`, `gzip`, and `compare`.
- Risks/study notes: tests an interactive/error-path combination, so it is useful for auditing destructive behavior on invalid CLI options.

## `sources/mold/third-party/zstd/tests/gzip/stdin.sh`
- Purpose: verifies `gzip` interprets `-` operands as stdin.
- Important symbols/configuration: runs `gzip -dc in - in < in > out 2>err` and expects output `aaa`, meaning explicit file input plus two stdin reads.
- Dependencies/integration: depends on `init.sh`, `gzip`, and `compare`.
- Risks/study notes: exercises mixed positional/stdin input semantics, which are easy to regress in CLI parsers.

## `sources/mold/third-party/zstd/tests/gzip/test-driver.sh`
- Purpose: Automake test driver wrapper that runs a test script, captures logs/TRS metadata, colors console output, and maps exit codes to PASS/FAIL/SKIP/XFAIL/etc.
- Important symbols/configuration: mandatory options `--test-name`, `--log-file`, `--trs-file`; `expect_failure`, `color_tests`, `enable_hard_errors`; trap-based cleanup; result mapping on `estatus` including special handling for `99`.
- Dependencies/integration: invoked by Automake’s parallel test harness, not by individual tests directly; writes both human-readable `.log` and machine-readable `.trs`.
- Risks/study notes: central integration point for exit-code semantics. If test outcomes look wrong in CI, this file is the first place to inspect.

## `sources/mold/third-party/zstd/tests/gzip/trailing-nul.sh`
- Purpose: regression for acceptance of exactly one trailing NUL byte after a gzip stream.
- Important symbols/configuration: builds `0.gz`, `00.gz`, `1.gz` with differing trailing bytes; expects exit codes matching loop variable values (`0`, `00`, `1`) and only successful decompressions for the valid trailing-NUL cases.
- Dependencies/integration: uses `init.sh`, `gzip`, `compare`.
- Risks/study notes: depends on shell numeric parsing of `00` as zero and encodes expectations in exit status rather than stderr matching. It is a compact malformed-trailer test.

## `sources/mold/third-party/zstd/tests/gzip/unpack-invalid.sh`
- Purpose: regression that invalid “unpack” input must fail instead of producing bogus decompressed bytes.
- Important symbols/configuration: iterates over two hard-coded escaped binary payloads written via `printf`; `gzip -d <in >out 2>err` must fail for each.
- Dependencies/integration: uses `init.sh` and `gzip`.
- Risks/study notes: only failure status is checked; it does not assert exact diagnostics or output emptiness. The visible binary fixtures are the primary artifact here.

## `sources/mold/third-party/zstd/tests/gzip/z-suffix.sh`
- Purpose: validates custom suffix handling with `-Sz`.
- Important symbols/configuration: compresses `F` to `Fz`, then decompresses back and compares with backup `G`.
- Dependencies/integration: uses `init.sh`, `gzip`, `compare`.
- Risks/study notes: there are two visible script defects: `fail` is never initialized, and `compare F G || fail\1` looks like a typo that would invoke `fail1` rather than set `fail=1`. This file is worth checking against upstream.

## `sources/mold/third-party/zstd/tests/gzip/zdiff.sh`
- Purpose: regression test for `zdiff` on compressed inputs, including unequal and equal cases.
- Important symbols/configuration: builds expected classic diff output for `a.gz` vs `b.gz`; expects exit status `1` and exact diff text, then verifies `zdiff a.gz a.gz` succeeds with no stdout/stderr.
- Dependencies/integration: uses `init.sh`, `gzip`, `zdiff`, `compare`.
- Risks/study notes: covers both semantic diff output and quiet-success behavior, so it is a good reference for wrapper-tool expectations.

## `sources/mold/third-party/zstd/tests/gzip/zgrep-context.sh`
- Purpose: regression for `zgrep -15` context-option passthrough.
- Important symbols/configuration: defines a local `seq()` replacement, first probes native `$GREP -15` support on plain input, skips with `77` if unsupported, then requires identical behavior through `zgrep`.
- Dependencies/integration: uses `init.sh`, `gzip`, `zgrep`, `awk`, and configurable `GREP`.
- Risks/study notes: host grep capability is a prerequisite, so this is intentionally environment-sensitive. The skip path is part of the test design, not a failure.

## `sources/mold/third-party/zstd/tests/gzip/zgrep-f.sh`
- Purpose: regression that `zgrep -f -` and some edge forms behave like `grep`.
- Important symbols/configuration: checks stdin-driven pattern file matching, optional Bash process substitution path, and `echo a-b | zgrep -e -`.
- Dependencies/integration: uses `init.sh`, `gzip`, `zgrep`, optionally Bash-specific `<(...)`.
- Risks/study notes: mixed POSIX and Bash-only coverage is deliberate. The Bash block temporarily disables POSIX mode, so shell behavior matters.

## `sources/mold/third-party/zstd/tests/gzip/zgrep-signal.sh`
- Purpose: ensures `zgrep` exits with the same signal-derived status as a pipeline writing into a broken pipe.
- Important symbols/configuration: uses Perl `POSIX::dup2` to build `write_to_dangling_pipe()`, first learns the host’s baseline signal status via `cat`, then compares `zgrep` against it.
- Dependencies/integration: relies on `init.sh`, `perl`, `POSIX`, `gzip`, `zgrep`.
- Risks/study notes: explicitly works around shell SIGPIPE portability issues, so this file is about signal semantics more than grep functionality.

## `sources/mold/third-party/zstd/tests/gzip/znew-k.sh`
- Purpose: checks `znew -K` works without needing external `compress(1)`.
- Important symbols/configuration: shadows `compress` with a failing local script; creates a `.Z` file via gzip output; `znew -K` must succeed and preserve the original file.
- Dependencies/integration: uses `init.sh`, `gzip`, `znew`, PATH precedence via `path_prepend_ .`.
- Risks/study notes: validates wrapper-tool dependency isolation. The basename-length comment hints at filename-sensitive internal logic.

## `sources/mold/third-party/zstd/tests/invalidDictionaries.c`
- Purpose: negative test that malformed dictionary blobs must be rejected by both compression and decompression dictionary constructors.
- Important symbols/configuration: hard-coded `invalidRepCode` fixture; `dictionary` struct/table; `ZSTD_createCDict(..., 1)` and `ZSTD_createDDict(...)` must both return `NULL`.
- Dependencies/integration: depends only on public `zstd.h`; acts as a focused API-level regression test.
- Risks/study notes: returns distinct codes `1` and `2` depending on which constructor wrongly accepted the data, which is useful for pinpointing regressions quickly.

## `sources/mold/third-party/zstd/tests/largeDictionary.c`
- Purpose: stress test streaming compression/decompression with very large window settings and huge total input volume.
- Important symbols/configuration: `compress()` wraps `ZSTD_compressStream2` plus immediate round-trip via `ZSTD_decompressStream`; main configures `windowLog=31`, multithreaded compression params, checksum, `btopt`, and compresses 11 GiB worth of 1 GiB chunks from a 2 GiB generated buffer.
- Dependencies/integration: uses `datagen.h`, `mem.h`, `ZSTD_STATIC_LINKING_ONLY`, `zstd.h`; exercises advanced/internal parameter ranges.
- Risks/study notes: memory footprint is enormous (`bufferSize = 1<<31`, `roundtrip = 1<<30`, plus `compressBound` output), so this is resource-heavy and likely intended for large-machine stress testing, not routine CI.

## `sources/mold/third-party/zstd/tests/legacy.c`
- Purpose: validates that legacy zstd frame versions still decompress correctly through simple, streaming, and frame-inspection APIs.
- Important symbols/configuration: embedded `COMPRESSED` and `EXPECTED` fixtures; `testSimpleAPI()`, `testStreamingAPI()`, `testFrameDecoding()`; uses `ZSTD_decompress`, `ZSTD_initDStream`/`ZSTD_decompressStream`, `ZSTD_decompressBound`, and `ZSTD_findFrameCompressedSize`.
- Dependencies/integration: depends on `zstd.h` and `zstd_errors.h`; requires build-time legacy support in libzstd.
- Risks/study notes: if compiled without legacy support it explicitly reports `ZSTD_error_prefix_unknown`. The embedded fixture set is the whole test value here.

## `sources/mold/third-party/zstd/tests/libzstd_builds.sh`
- Purpose: build-matrix sanity test for libzstd feature toggles and ELF stack permissions.
- Important symbols/configuration: repeatedly builds `../lib/libzstd.a` under `ZSTD_LIB_COMPRESSION`, `ZSTD_LIB_DECOMPRESSION`, `ZSTD_LIB_DEPRECATED`, `ZSTD_LIB_DICTBUILDER`; inspects object membership with `nm`; checks `GNU_STACK` via `readelf`.
- Dependencies/integration: tied directly to the library makefiles and archive layout; verifies packaging/build configuration rather than runtime behavior.
- Risks/study notes: assumes `nm`, `readelf`, and specific object names such as `zstd_v07.o` and `zbuff_compress.o`. That makes it sensitive to build-system or object-file reorganization.

## `sources/mold/third-party/zstd/tests/longmatch.c`
- Purpose: compression stress test aimed at provoking long-match handling crashes/segfaults.
- Important symbols/configuration: sets a small `windowLog=18` with custom chain/hash/search/minMatch/targetLength/strategy; fills a buffer with identical prefix/suffix plus random middle data; repeatedly compresses until `toCompress = 1<<33`.
- Dependencies/integration: depends on `mem.h` and `ZSTD_STATIC_LINKING_ONLY`; uses streaming `ZSTD_compressStream` and `ZSTD_flushStream`.
- Risks/study notes: this is primarily a crash-finder, not a correctness test, since it never decompresses or validates output. Randomized block sizes mean failures may be seed/host dependent.

## `sources/mold/third-party/zstd/tests/loremOut.c`
- Purpose: emits arbitrarily large lorem-ipsum-like data to stdout for test input generation.
- Important symbols/configuration: `LOREM_genOut(size, seed)` loops paragraph-sized chunks via `LOREM_genBlock`; uses `SET_BINARY_MODE(stdout)` and adjusts final chunk size.
- Dependencies/integration: depends on `lorem.h` and `platform.h`; intended as a helper utility for tests needing deterministic compressible streams.
- Risks/study notes: `fwrite()` return value is not checked, which the comment acknowledges. Beyond one paragraph it intentionally diverges from `LOREM_genBuffer`.

## `sources/mold/third-party/zstd/tests/loremOut.h`
- Purpose: declaration-only header for the lorem stdout generator.
- Important symbols/configuration: exposes `void LOREM_genOut(unsigned long long size, unsigned seed);`.
- Dependencies/integration: small interface layer consumed by test utilities that want generated data without linking larger helpers.
- Risks/study notes: no include guards are visible in this snippet, so guard strategy likely depends on broader project conventions.

## `sources/mold/third-party/zstd/tests/paramgrill.c`
- Purpose: large standalone benchmark/optimizer for zstd compression parameters, capable of single-run benchmarking, level-table generation, and constrained hill-climbing optimization.
- Important symbols/configuration: core types `paramValues_t`, `constraint_t`, `winnerInfo_t`, `memoTable_t`; conversion helpers `pvalsToCParams`/`cParamsToPVals`; benchmarking path `BMK_benchMemInvertible`; optimization path `climbOnce`, `optimizeFixedStrategy`, `optimizeForSize`; extensive CLI parsing for `--optimize=`, `--zstd=`, `--display=`, `-S`, `-T`, `-B`, `-D`.
- Dependencies/integration: pulls in many test/bench internals (`util.h`, `timefn.h`, `benchfn.h`, `benchzstd.h`, `datagen.h`, `xxhash.h`, `zstd_internal.h`) plus `ZSTD_STATIC_LINKING_ONLY`; this is tightly coupled to zstd’s internal benchmarking ecosystem.
- Risks/study notes: very stateful and heuristic-driven, with many globals (`g_*`) and platform/resource assumptions. Best study order is CLI parsing -> parameter mapping -> benchmark wrapper -> optimizer/memoization. It is both a test tool and a tuning research harness, not production library code.

## `sources/mold/third-party/zstd/tests/playTests.sh`
- Purpose: massive end-to-end CLI regression suite for `zstd`, format-compatibility modes, dictionary tooling, metadata preservation, frame handling, async I/O, multithreading, and many edge cases.
- Important symbols/configuration: helper wrappers `zstd()`, `datagen()`, `roundTripTest()`, `fileRoundTripTest()`, `assertSameMTime()`, `assertSamePermissions()`; extensive env-driven configuration via `ZSTD_BIN`, `DATAGEN_BIN`, `EXE_PREFIX`, `UNAME`, `OS`, `size`; optional gates for gzip/xz/lz4, sudo/block-device tests, and `--test-large-data`.
- Dependencies/integration: orchestrates binaries from `../programs` and `../tests`, plus many host tools (`diff`, `md5sum`, `tar`, `gzip`, `xz`, `lz4`, `readelf`, `losetup`, `sudo`); this is the highest-level integration script in the visible set.
- Risks/study notes: very broad and platform-sensitive; it assumes a writable working directory and uses many `tmp*` names. `set -e` means subtle command-behavior changes can abort the whole suite early. Use it as a coverage map for CLI surface area.

## `sources/mold/third-party/zstd/tests/poolTests.c`
- Purpose: concurrency test suite for the internal thread-pool implementation.
- Important symbols/configuration: assertion macros, `testOrder()`, `testWait()`, `testThreadReduction()`, `testAbruptEnding()`; exercises `POOL_create`, `POOL_add`, `POOL_resize`, `POOL_free`; uses pthread mutex/cond wrappers from zstd threading abstractions.
- Dependencies/integration: depends on `pool.h`, `threading.h`, `util.h`, `timefn.h`; validates internal job scheduling semantics rather than compression behavior.
- Risks/study notes: `testOrder()` assumes jobs complete in index order because `fn()` increments shared state under a mutex, so it is checking eventual serial consistency more than arbitrary execution order. Resize/shutdown behavior is the interesting part.

## `sources/mold/third-party/zstd/tests/rateLimiter.py`
- Purpose: tiny stdin->stdout throttling utility used as a `pv`-like rate limiter in tests.
- Important symbols/configuration: interprets `sys.argv[1]` as MB/s; computes `to_read` from elapsed wall-clock time with a 1 MiB cap; ignores `KeyboardInterrupt` and `BrokenPipeError`.
- Dependencies/integration: standard-library only (`sys`, `time`); intended as an auxiliary test pipe component.
- Risks/study notes: it does not “catch up” after blocking, as the header notes, so throughput is conservative rather than exact. No argument validation is present.

## `sources/mold/third-party/zstd/tests/regression/Makefile`
- Purpose: build recipe for the `tests/regression` harness and its local helper objects.
- Important symbols/configuration: uses `curl-config` for flags/libs, sets `PROGDIR`, `LIBDIR`, `ZSTD_CPPFLAGS`; builds `xxhash.o`, `util.o`, `data.o`, `config.o`, `method.o`, `result.o`, `test.o`; target `libzstd.a` invokes `make -C ../../lib libzstd.a-mt` then copies the archive locally.
- Dependencies/integration: couples regression tests to the in-tree zstd library, programs utilities, and libcurl; output binary is `test`.
- Risks/study notes: build portability depends on `curl-config` and the presence of `libzstd.a-mt` in the lib makefiles. Local copying of `libzstd.a` means stale artifacts are possible if clean rules are skipped.
