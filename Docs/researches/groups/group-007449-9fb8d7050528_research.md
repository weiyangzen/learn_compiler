## `sources/mold/third-party/zstd/programs/lorem.c`
Purpose: synthetic lorem-ipsum text generator for compression/benchmark scenarios. Key symbols/config: `kWords`, weighted length distribution (`kWeights`, `g_distrib`), PRNG `LOREM_rand()`, public entrypoint `LOREM_genBlock()` plus `LOREM_genBuffer()`. Dependencies: `lorem.h`, libc string/assert/limits. Integration: feeds CLI/test tooling that needs compressible text with more text-like structure than purely statistical generators. Risks/study notes: file-level globals (`g_ptr`, `g_nbChars`, `g_randRoot`) make it explicitly non-concurrent; capitalization assumes ASCII; buffer termination is by controlled byte count, not C-string semantics.

## `sources/mold/third-party/zstd/programs/lorem.h`
Purpose: public interface for the lorem generator. Key API: `LOREM_genBuffer()` for full-buffer generation and `LOREM_genBlock()` for optional first-sentence and single-paragraph modes. Dependencies: only `<stddef.h>`. Integration: thin ABI surface used by other `programs/` or `tests/` code. Risks/study notes: comments define semantics well; callers must provide writable buffers and not expect NUL termination.

## `sources/mold/third-party/zstd/programs/platform.h`
Purpose: central platform/compiler feature-detection header. Key configuration: Visual Studio warning/workaround macros, `__64BIT__`, large-file feature macros, `PLATFORM_POSIX_VERSION`, console detection `IS_CONSOLE()`, binary/sparse file macros, defaults such as `ZSTD_SPARSE_DEFAULT`, `ZSTD_SETPRIORITY_SUPPORT`, `ZSTD_NANOSLEEP_SUPPORT`. Dependencies: heavily conditional system headers (`unistd.h`, `io.h`, `windows.h`, `winioctl.h`, `stdio.h`). Integration: included early by `util.h`, `timefn.c`, CLI code to normalize OS behavior and feature-test macros. Risks/study notes: include order matters because it sets feature macros before system headers; many platform branches increase maintenance risk.

## `sources/mold/third-party/zstd/programs/timefn.c`
Purpose: portable monotonic-ish timing backend. Key symbols: `UTIL_getTime()` with Windows/macOS/POSIX/C11/C90 fallbacks, span helpers, `UTIL_waitForNextTick()`, and `UTIL_support_MT_measurements()`. Dependencies: `timefn.h`, `platform.h`, `time.h`, platform-specific timing APIs. Integration: benchmarking and tracing rely on nanosecond/microsecond spans from this wrapper. Risks/study notes: final fallback uses `clock()` and marks MT measurements unsupported; `UTIL_waitForNextTick()` busy-spins.

## `sources/mold/third-party/zstd/programs/timefn.h`
Purpose: public timing types and helpers. Key symbols: `PTime`, `UTIL_time_t`, `UTIL_TIME_INITIALIZER`, span conversion APIs, `SEC_TO_MICRO`. Dependencies: `<stdint.h>`/`<inttypes.h>` when available. Integration: shared ABI for benchmarks, trace logging, and utility timing. Risks/study notes: `UTIL_time_t` absolute values are intentionally meaningless; only differences are valid.

## `sources/mold/third-party/zstd/programs/util.c`
Purpose: large portability/utilities implementation for file metadata, path handling, filename-table management, directory expansion, mirrored output dirs, console checks, human-readable sizes, and CPU core counting. Key symbols/config: `CONTROL`, global display/trace flags, `UTIL_*stat`, `UTIL_createExpandedFNT()`, mirror helpers, fake console toggles, `UTIL_countCores()`. Dependencies: `util.h`, broad libc/syscall surface, plus `platform.h` behavior via header ordering. Integration: this is core infrastructure for `zstdcli.c`, tracing, tests, and file-processing logic. Risks/study notes: many global flags are process-global and not thread-safe; `CONTROL` aborts process instead of propagating errors; recursive directory walking and path mirroring are platform-sensitive and security-relevant (`..` filtering is explicit but narrow).

## `sources/mold/third-party/zstd/programs/util.h`
Purpose: public utility API and portability macros. Key declarations: large-file `UTIL_fseek`, sleep/priority macros, `stat_t` abstraction, path separator/`STRDUP`, file-stat APIs, console helpers, `FileNamesTable`, directory-expansion support macros, and CPU-count APIs. Dependencies: `platform.h`, libc/sys headers, `../lib/common/mem.h`. Integration: primary shared header across CLI and auxiliary tools. Risks/study notes: comments encode important ownership/lifetime rules for `FileNamesTable`; callers must respect table capacity when using `UTIL_refFilename()`.

## `sources/mold/third-party/zstd/programs/windres/verrsrc.h`
Purpose: minimal Windows resource constants needed to build `zstd.res` from a resource script. Key symbols: `VS_VERSION_INFO`, `VS_FFI_FILEFLAGSMASK`, `VOS_NT_WINDOWS32`, `VFT_DLL`, `VFT2_UNKNOWN`. Dependencies: none. Integration: binary/resource-tooling support for Windows builds. Risks/study notes: intentionally sparse; any resource-script expansion may need more Win32 defines elsewhere.

## `sources/mold/third-party/zstd/programs/zstdcli.c`
Purpose: main CLI frontend for compression, decompression, listing, benchmarking, and dictionary training. Key symbols/config: display defaults, env vars `ZSTD_CLEVEL`/`ZSTD_NBTHREADS`, many parsing helpers (`readU32FromChar*`, `parse*Parameters()`), symlink-based preset behaviors (`gzip`, `zstdcat`, etc.), and the monolithic `main()`. Dependencies: `platform.h`, `util.h`, `fileio*`, optional `benchzstd.h`, `dibio.h`, `zstdcli_trace.h`, `../lib/zstd.h`. Integration: orchestrates user-facing behavior and maps parsed options into `FIO_*`, `BMK_*`, and `DiB_*` backends. Risks/study notes: option parsing is dense and stateful, with many compile-time feature gates; global CLI state and symlink mode overloading make regression testing important; numeric parsers intentionally reject unknown suffixes and are covered by CLI tests.

## `sources/mold/third-party/zstd/programs/zstdcli_trace.c`
Purpose: optional CSV trace logger that hooks zstd’s weak trace callbacks. Key symbols: `TRACE_enable()`, `TRACE_finish()`, `TRACE_log()`, override exports `ZSTD_trace_*_{begin,end}` guarded by `#if ZSTD_TRACE`. Dependencies: `timefn.h`, `util.h`, `../lib/zstd.h`, `../lib/common/zstd_trace.h`, `threading.h`. Integration: activated from CLI `--trace`; records compression/decompression metadata and duration. Risks/study notes: uses global file/mutex state; `ratio` divides by `compressedSize` without a visible zero guard; asserts hard-require CLI/library version match.

## `sources/mold/third-party/zstd/programs/zstdcli_trace.h`
Purpose: tiny public interface for enabling/shutting down tracing. Key API: `TRACE_enable()` and `TRACE_finish()`. Dependencies: none. Integration: used by CLI argument handling and cleanup. Risks/study notes: no configuration surface beyond filename; actual behavior is compiled out when `ZSTD_TRACE` is false.

## `sources/mold/third-party/zstd/tests/DEPRECATED-test-zstd-speed.py`
Purpose: deprecated benchmark automation that polls branches, rebuilds variants, compares speed/ratio history, and emails regressions. Key symbols/config: shell-heavy `execute()`, git helpers, `benchmark_and_compare()`, persistent per-branch commit/result files, many CLI args. Dependencies: git, make, mutt/mail, gcc/clang, OS load average, shell commands. Integration: legacy CI/perf workflow outside the core build. Risks/study notes: header already flags deprecation and filename-with-spaces limitation; uses `shell=True`, destructive `git checkout -- .`, and branch polling loops, so it is operationally fragile.

## `sources/mold/third-party/zstd/tests/Makefile`
Purpose: top-level build/test orchestration for zstd test binaries and scripts. Key configuration: imports `../lib/libzstd.mk`, constructs object lists for common/compress/decompress/legacy, defines multithread flags, many targets (`fullbench`, `fuzzer`, `zstreamtest`, `decodecorpus`, CLI tests, valgrind). Dependencies: make, compiler toolchain, optional pthreads, Python, QEMU, valgrind, shell utilities. Integration: canonical test/benchmark build entrypoint for this subtree. Risks/study notes: many platform/feature conditionals and some targets explicitly marked “broken”; target graph is broad and mixes build, run, and cleanup concerns.

## `sources/mold/third-party/zstd/tests/automated_benchmarking.py`
Purpose: newer automation for benchmarking release/current/PR builds and surfacing regressions. Key symbols/config: GitHub API polling, build descriptors, `clone_and_build()`, per-level/file benchmark comparison, optional dictionary mode, continuous loop. Dependencies: `urllib.request`, git/make via subprocess/`os.system`, local benchmark corpus. Integration: perf monitoring script for PRs or current checkout. Risks/study notes: visible correctness issues include `frequenc` typo in `onetime` mode and `get_regressions_dictionary()` returning inside the loop after the first level; build/clone steps rely on shell commands and no cleanup isolation.

## `sources/mold/third-party/zstd/tests/bigdict.c`
Purpose: stress test very large-window streaming compression/decompression with huge buffers. Key symbols/config: `compress()` round-trips streamed output immediately through `ZSTD_decompressStream()`, main sets many explicit `ZSTD_c_*` parameters and `ZSTD_d_windowLogMax`, then compresses 11 GiB worth of 1 GiB chunks from a 2 GiB buffer. Dependencies: `datagen.h`, `mem.h`, static-linking-only `zstd.h`. Integration: targeted regression/stability test for large dictionaries/windows. Risks/study notes: requires massive memory/address space and returns early on some failures without cleanup; good file to study for streamed `compressStream2`/`decompressStream` interplay.

## `sources/mold/third-party/zstd/tests/checkTag.c`
Purpose: validates that a release tag string matches the library version prefix. Key symbols: `validate()` and simple `main()` exit codes. Dependencies: libc string/stdio and `zstd.h` for `ZSTD_VERSION_STRING`. Integration: release automation sanity check. Risks/study notes: implementation only checks `v` + exact version prefix + extra trailing chars, not the full documented numeric tag grammar.

## `sources/mold/third-party/zstd/tests/check_size.py`
Purpose: fail if a file exceeds a byte-size limit. Key logic: positional args, `os.path.getsize()`, exit nonzero on missing file or oversize. Dependencies: stdlib only. Integration: likely used in packaging or size-regression checks. Risks/study notes: intentionally minimal; no success output and no lower-bound/format validation beyond integer parse.

## `sources/mold/third-party/zstd/tests/cli-tests/basic/args.sh`
Purpose: negative CLI parsing smoke tests for bad options/arguments. Key cases: unknown long/short flags, malformed `--adapt`, malformed `--train-cover`. Dependencies: shell test harness functions like `println` and a `zstd` binary in PATH. Integration: verifies parser rejects invalid input. Risks/study notes: no `set -e` and no explicit `die` checks, so the script mainly relies on commands failing and later harness behavior.

## `sources/mold/third-party/zstd/tests/cli-tests/basic/help.sh`
Purpose: smoke test help output paths. Key cases: `-h`, `-H`, `--help`. Dependencies: shell plus `println`/`zstd`. Integration: exercises early-exit help handling in `zstdcli.c`. Risks/study notes: only checks successful execution, not exact output text.

## `sources/mold/third-party/zstd/tests/cli-tests/basic/memlimit.sh`
Purpose: validates numeric-suffix parsing for `--memory`. Key cases: rejects bogus suffixes/strings and accepts plain, `K`, `KB`, `KiB`, `M`, `MB`, `MiB`. Dependencies: shell harness and `die`. Integration: directly covers `readU32FromChar()`/`NEXT_UINT32` behavior in CLI parsing. Risks/study notes: strong parser regression test because accepted/rejected suffixes are explicit.

## `sources/mold/third-party/zstd/tests/cli-tests/basic/output_dir.sh`
Purpose: ensures empty output directory arguments are rejected. Key cases: `--output-dir-mirror=""` and `--output-dir-flat=""`. Dependencies: shell harness. Integration: covers explicit empty-string checks in `zstdcli.c`. Risks/study notes: narrow but important validation for path handling.

## `sources/mold/third-party/zstd/tests/cli-tests/basic/version.sh`
Purpose: version flag smoke test. Key cases: `-V` and `--version`. Dependencies: shell and `zstd`. Integration: verifies `printVersion()` early-exit path. Risks/study notes: no assertions on verbose/default formatting.

## `sources/mold/third-party/zstd/tests/cli-tests/cltools/zstdgrep.sh`
Purpose: smoke test wrapper tool `zstdgrep`. Key cases: good path and bad path invocation. Dependencies: shell harness plus external `zstdgrep`. Integration: validates ancillary command-line tool packaging. Risks/study notes: only checks command behavior at a high level, not grep semantics in detail.

## `sources/mold/third-party/zstd/tests/cli-tests/cltools/zstdless.sh`
Purpose: smoke test wrapper tool `zstdless`. Key cases: normal file, pass-through of `less` flags, bad path. Dependencies: shell harness, `zstdless`, and likely `less`. Integration: validates argument forwarding and decompression wrapper availability. Risks/study notes: interactive pager behavior can be environment-sensitive.

## `sources/mold/third-party/zstd/tests/cli-tests/common/format.sh`
Purpose: shared shell helpers for format-related tests. Key functions: `zstd_supports_format()` checks `zstd -h` output, `format_extension()` maps CLI format names to filename extensions. Dependencies: `platform.sh`, `grep`. Integration: reduces duplication across compression format tests. Risks/study notes: help-text parsing couples tests to presentation strings.

## `sources/mold/third-party/zstd/tests/cli-tests/common/mtime.sh`
Purpose: shared helper to compare file modification times across platforms. Key config: chooses `stat -c %Y` vs BSD `stat -f %m`; exports `assertSameMTime()`. Dependencies: `platform.sh`, `stat`, `die`. Integration: supports file-stat preservation tests. Risks/study notes: platform branching is simple but assumes listed `stat` variants cover all runners.

## `sources/mold/third-party/zstd/tests/cli-tests/common/permissions.sh`
Purpose: shared helper to assert file permissions. Key config: GNU/BSD `stat` format selection and helpers `assertFilePermissions()`/`assertSamePermissions()`. Dependencies: `platform.sh`, `stat`, `die`. Integration: supports metadata-preservation tests around `UTIL_fchmod()`/`UTIL_setFDStat()`. Risks/study notes: compares numeric modes only, not owners/groups.

## `sources/mold/third-party/zstd/tests/cli-tests/common/platform.sh`
Purpose: test-suite platform normalization shell script. Key config: derives `UNAME`, `INTOVOID`, `DEVDEVICE`, platform MD5 command, `DIFF`, and runtime `hasMT` by probing `zstd -T2`. Dependencies: shell environment, `uname`, `zstd`, `grep`. Integration: sourced by many CLI tests for OS-specific command differences. Risks/study notes: runtime probing via stderr text is brittle if messages change.

## `sources/mold/third-party/zstd/tests/cli-tests/compression/adapt.sh`
Purpose: exercises adaptive compression mode. Key cases: basic `--adapt` round-trip and verbose log grep for “faster speed , lighter compression”, including with `--no-progress`. Dependencies: `datagen`, `grep`, shell. Integration: covers adaptive-mode plumbing and user-visible verbosity. Risks/study notes: log-string matching is fragile and performance-sensitive.

## `sources/mold/third-party/zstd/tests/cli-tests/compression/basic.sh`
Purpose: broad smoke test for core compression flows. Key cases: force/keep/check flags, `--`, output file naming, stdout compression, gzip symlink behavior, `--rm`. Dependencies: shell, `zstd`, optional gzip symlink, `println`. Integration: covers many default CLI branches in `zstdcli.c` and file I/O. Risks/study notes: breadth is good, but assertions are mostly “command succeeds and round-trips.”

## `sources/mold/third-party/zstd/tests/cli-tests/compression/compress-literals.sh`
Purpose: tests explicit literal-compression toggles. Key cases: `--no-compress-literals` and `--compress-literals` across normal and `--fast` levels. Dependencies: shell, `zstd`. Integration: covers `literalCompressionMode` propagation into prefs. Risks/study notes: validates functionality by round-trip only, not by inspecting frame properties.

## `sources/mold/third-party/zstd/tests/cli-tests/compression/format.sh`
Purpose: tests alternate output formats. Key cases: `--format=zstd` always, and conditional gzip/lz4/xz/lzma support based on help output. Dependencies: shared `format.sh`, shell, `zstd`. Integration: covers format selection and filename extension handling. Risks/study notes: support detection via help text may miss mismatches between advertised and actual capability.

## `sources/mold/third-party/zstd/tests/cli-tests/compression/golden.sh`
Purpose: regression test against the checked-in golden compression corpus. Key cases: recursive mirror-output compression, test mode verification, target compressed block size, and a noted PR `#3517` regression scenario with `--zstd=mml=7`. Dependencies: `ZSTD_REPO_DIR`, shell, golden corpus. Integration: higher-value corpus-based compression regression coverage. Risks/study notes: depends on external golden data tree and recursive output-dir logic.

## `sources/mold/third-party/zstd/tests/cli-tests/compression/gzip-compat.sh`
Purpose: tests gzip-compatibility mode via symlinked executable behavior. Key cases: `--fast`, `--best`, and `-n/--no-name` filename suppression. Dependencies: `ZSTD_SYMLINK_DIR`, shell, grep. Integration: covers symlink-mode branches in `zstdcli.c`. Risks/study notes: uses `grep` on `.gz` payload to infer stored filename behavior, which is a coarse but practical check.

## `sources/mold/third-party/zstd/tests/cli-tests/compression/levels.sh`
Purpose: validates compression level ordering, defaults, clamping, overflow rejection, and env-var precedence. Key cases: `--fast`, standard levels, `--max`, `ZSTD_CLEVEL`, and command-line override. Dependencies: `datagen`, shell helpers like `cmp_size`/`die`. Integration: directly exercises numeric parsing and `init_cLevel()`/level-clamp logic. Risks/study notes: strong behavioral coverage; 32-bit path explicitly skips `--max`.

## `sources/mold/third-party/zstd/tests/cli-tests/compression/long-distance-matcher.sh`
Purpose: smoke test for `--long`. Key cases: default and explicit window log. Dependencies: shell, `zstd`. Integration: covers `ldmFlag`/`windowLog` handling. Risks/study notes: minimal validation beyond round-trip success.

## `sources/mold/third-party/zstd/tests/cli-tests/compression/multi-threaded.sh`
Purpose: smoke test for multithread-related CLI switches. Key cases: `--single-thread`, `-T2`, `-T0`, `--auto-threads`, `--rsyncable`, and decompression warning scenarios. Dependencies: shell, `zstd`. Integration: exercises `nbWorkers` resolution and decompression MT warning path. Risks/study notes: does not assert exact worker counts; primarily catches crashes/regressions.

## `sources/mold/third-party/zstd/tests/cli-tests/compression/multiple-files.sh`
Purpose: validates mixed multi-file and stdin handling for compression/decompression. Key cases: file/stdin mixtures, `-d` with multiple compressed inputs, and `-c` output aggregation. Dependencies: shell, `zstd`, `cat`. Integration: targets filename-table handling and `stdinmark` logic in CLI/file I/O. Risks/study notes: output checks are manual/implicit via command success and printed contents.

## `sources/mold/third-party/zstd/tests/cli-tests/compression/row-match-finder.sh`
Purpose: smoke test row-match-finder toggles. Key cases: `--row-match-finder` and `--no-row-match-finder` at level 7. Dependencies: shell, `zstd`. Integration: covers `useRowMatchFinder` propagation. Risks/study notes: no output/property assertions beyond success.

## `sources/mold/third-party/zstd/tests/cli-tests/compression/stream-size.sh`
Purpose: tests streaming input size hints. Key cases: `--stream-size` and `--size-hint` on piped `datagen` output. Dependencies: `datagen`, shell, `zstd`. Integration: covers prefs fields `streamSrcSize` and `srcSizeHint`. Risks/study notes: round-trip-only validation.

## `sources/mold/third-party/zstd/tests/cli-tests/compression/verbose-wlog.sh`
Purpose: exercises verbose listing/output around high compression and long mode. Key cases: `-vv -19` compress+list and `--long` variant. Dependencies: `platform.sh`, shell, `zstd`. Integration: checks user-visible reporting of window-related metadata. Risks/study notes: no explicit greps, so mostly a smoke test for verbose paths.

## `sources/mold/third-party/zstd/tests/cli-tests/compression/window-resize.sh`
Purpose: regression test around large-window streaming without content size. Key cases: generate 1 GiB input, compress with `--long=30 -1 --single-thread --no-content-size`, then list metadata. Dependencies: `datagen`, shell, `zstd`. Integration: covers window resizing/reporting behavior. Risks/study notes: expensive test; comments mention noisy stderr but the script itself only removes outputs afterward.

## `sources/mold/third-party/zstd/tests/cli-tests/decompression/detectErrors.sh`
Purpose: ensures known-bad compressed files fail integrity testing. Key cases: iterate over `golden-decompression-errors` corpus and require `zstd -t` failure. Dependencies: `ZSTD_REPO_DIR`, shell `die`. Integration: negative decompression/regression coverage. Risks/study notes: simple and strong as long as corpus stays curated.

## `sources/mold/third-party/zstd/tests/cli-tests/decompression/golden.sh`
Purpose: smoke test that all files in golden decompression corpus pass recursive test mode. Key case: `zstd -r -t "$GOLDEN_DIR"`. Dependencies: `ZSTD_REPO_DIR`, shell. Integration: corpus-level decompression compatibility check. Risks/study notes: only validates test mode, not extracted output contents.

## `sources/mold/third-party/zstd/tests/cli-tests/decompression/pass-through.sh`
Purpose: comprehensive pass-through behavior test for plain files in decompression-style modes and cat-style symlinks. Key cases: short files, symlinked `zstdcat`/`zcat`/`gzcat`, mixed compressed/plain inputs, legacy `-dcf`, explicit disablement failures. Dependencies: `platform.sh`, `ZSTD_SYMLINK_DIR`, shell utilities. Integration: directly covers CLI pass-through defaults and explicit toggles in `zstdcli.c`. Risks/study notes: one of the more behaviorally rich decompression tests; many semantics hinge on symlink-mode presets.

## `sources/mold/third-party/zstd/tests/cli-tests/dict-builder/empty-input.sh`
Purpose: checks dictionary training with one empty input among many generated samples. Key cases: generate 50 files plus `empty`, then `zstd -q --train empty file*`. Dependencies: `datagen`, shell. Integration: negative/edge coverage for dictionary trainer input handling. Risks/study notes: no explicit assertion beyond command success.

## `sources/mold/third-party/zstd/tests/cli-tests/dict-builder/no-inputs.sh`
Purpose: tests training mode with no inputs. Key case: `zstd --train`. Dependencies: shell. Integration: covers CLI validation for missing training files. Risks/study notes: script has no `set -e` or explicit expected-failure check, so harness behavior matters.

## `sources/mold/third-party/zstd/tests/cli-tests/dictionaries/dictionary-mismatch.sh`
Purpose: validates that decompression requires the correct dictionary. Key cases: compress with `dicts/0`, succeed with matching dict, fail with wrong/no dict. Dependencies: `platform.sh`, shell, prebuilt `files/` and `dicts/` fixtures. Integration: important dictionary-ID/mismatch regression coverage. Risks/study notes: large data-generation block is disabled with `if [ false ]`, so this test relies entirely on prechecked fixtures.

## `sources/mold/third-party/zstd/tests/cli-tests/dictionaries/golden.sh`
Purpose: golden dictionary smoke test. Key cases: compress and test using checked-in HTTP dictionary fixture. Dependencies: `ZSTD_REPO_DIR`, shell. Integration: validates end-to-end dictionary usage against stable corpus data. Risks/study notes: narrow but useful fixture-backed regression check.

## `sources/mold/third-party/zstd/tests/cli-tests/file-handling/directory-mirror.sh`
Purpose: tests mirrored output-directory behavior across relative, in-directory, absolute, and dot-containing paths. Key cases: recursive compress/decompress using `--output-dir-mirror` and recursive `diff`. Dependencies: shell, `diff`, `zstd`. Integration: directly exercises `UTIL_createMirroredDestDirName()` and related path-trimming logic. Risks/study notes: strong coverage for path normalization; especially relevant because `util.c` contains bespoke trimming and `..` rejection logic.

## `sources/mold/third-party/zstd/tests/cli-tests/file-stat/compress-file-to-dir-without-write-perm.sh`
Purpose: regression test for file-stat tracing while writing into a directory with no permissions, referencing issue `#3523`. Key cases: compress with `--trace-file-stat -o out/file.zst`, then verify archive. Dependencies: `datagen`, shell. Integration: targets metadata/stat code paths under awkward filesystem permissions. Risks/study notes: no `set -e`; behavior depends on environment allowing the specific chmod scenario.

## `sources/mold/third-party/zstd/tests/cli-tests/file-stat/compress-file-to-file.sh`
Purpose: tests file-stat tracing during file-to-file compression with preset source permissions. Key cases: source `chmod 642`, compress with `--trace-file-stat`, test output. Dependencies: `datagen`, shell. Integration: covers file metadata observation/copying paths. Risks/study notes: does not assert final permission values directly.

## `sources/mold/third-party/zstd/tests/cli-tests/file-stat/compress-file-to-stdout.sh`
Purpose: tests stat tracing when compressing a file to stdout. Key cases: `zstd file -cq --trace-file-stat > file.zst`. Dependencies: `datagen`, shell. Integration: ensures trace/stat path works without destination file metadata updates. Risks/study notes: simple smoke coverage only.

## `sources/mold/third-party/zstd/tests/cli-tests/file-stat/compress-stdin-to-file.sh`
Purpose: tests stat tracing for stdin-to-file compression. Key cases: redirected stdin plus `-o file.zst`. Dependencies: `datagen`, shell. Integration: covers no-source-filename path with destination metadata handling. Risks/study notes: minimal assertion surface.

## `sources/mold/third-party/zstd/tests/cli-tests/file-stat/compress-stdin-to-stdout.sh`
Purpose: tests stat tracing for stdin-to-stdout compression. Key cases: redirected stdin, `-cq`, output redirection. Dependencies: `datagen`, shell. Integration: exercises the pure stream path. Risks/study notes: only verifies resulting archive is testable.

## `sources/mold/third-party/zstd/tests/cli-tests/file-stat/decompress-file-to-file.sh`
Purpose: tests stat tracing on file-to-file decompression. Key cases: create archive, set archive permissions, decompress with `--trace-file-stat`. Dependencies: `datagen`, shell. Integration: relevant to `UTIL_setFDStat()`/permission restoration code paths. Risks/study notes: again, no explicit permission/mtime assertions here.

## `sources/mold/third-party/zstd/tests/cli-tests/file-stat/decompress-file-to-stdout.sh`
Purpose: tests stat tracing when decompressing a file to stdout. Key cases: `zstd -dcq --trace-file-stat file.zst > file`. Dependencies: `datagen`, shell. Integration: stream-output stat tracing path. Risks/study notes: smoke only.

## `sources/mold/third-party/zstd/tests/cli-tests/file-stat/decompress-stdin-to-file.sh`
Purpose: tests stat tracing for stdin-to-file decompression. Key cases: archive piped via stdin with `-o file`. Dependencies: `datagen`, shell. Integration: no-input-filename branch for decompression metadata handling. Risks/study notes: minimal correctness check.

## `sources/mold/third-party/zstd/tests/cli-tests/file-stat/decompress-stdin-to-stdout.sh`
Purpose: tests stat tracing for stdin-to-stdout decompression. Key cases: `< file.zst > file` with `-dcq --trace-file-stat`. Dependencies: `datagen`, shell. Integration: pure stream decompression path. Risks/study notes: smoke only.

## `sources/mold/third-party/zstd/tests/cli-tests/progress/no-progress.sh`
Purpose: verifies situations where progress output should stay hidden. Key config: sources `platform.sh`, iterates many argument combinations involving fake-console flags, quiet modes, and `--no-progress` across file/pipe/multi-file operations. Dependencies: shell harness, `zstd`. Integration: covers `UTIL_isConsole()` faking plus `FIO_setProgressSetting()` decision logic. Risks/study notes: script does not grep stderr, so it mainly ensures commands succeed under those flag combinations rather than asserting absence of text.

## `sources/mold/third-party/zstd/tests/cli-tests/progress/progress.sh`
Purpose: companion smoke test for cases where progress output should be enabled. Key config: combinations of `--progress`, fake stderr console, and quiet mode across many I/O shapes. Dependencies: `platform.sh`, shell, `zstd`. Integration: exercises explicit/implicit progress enabling paths. Risks/study notes: like `no-progress.sh`, it does not inspect emitted progress text directly, so coverage is behavioral but shallow.
