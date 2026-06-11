## `sources/mold/third-party/zstd/tests/fuzzer.c`
Purpose: monolithic zstd test driver combining unit tests, regression tests, API contract checks, memory-behavior probes, long-running stateful tests, and randomized fuzzing. It exercises both public APIs and internal/static-linking-only surfaces.

Important symbols/configuration:
- Global test controls: `g_displayLevel`, `g_refreshRate`, `FUZ_compressibility_default`, `nbTestsDefault`.
- Assertion/error macros: early `CHECK`/`CHECK_Z` abort immediately; later redefined versions include `seed` and `testNb` for fuzz diagnostics.
- Random/data helpers: `FUZ_rand()`, `FUZ_highbit32()`, `FUZ_rLogLength()`, `FUZ_randomLength()`, `findDiff()`.
- Sequence helpers: `FUZ_decodeSequences()`, `FUZ_getLitSize()`, `FUZ_transferLiterals()` validate sequence-generation/compress-from-sequences APIs.
- Test entrypoints: `basicUnitTests()`, `longUnitTests()`, `fuzzerTests()`, optional `FUZ_mallocTests()`, and `main()` CLI parsing.
- CLI knobs: `-i`, `-T`, `-s`, `-t`, `-P`, `-v`, `-q`, `--memtest`, `--no-big-tests`, `--long-tests`.

Dependencies:
- Public zstd/dict APIs: `zstd.h`, `zdict.h`, `zstd_errors.h`.
- Internal/private test targets: `zstd_internal.h`, `debug.h`, `fse.h`, `mem.h`, `threading.h`, `timefn.h`, `datagen.h`, `xxhash.h`.
- Platform-specific malloc accounting on macOS via `<malloc/malloc.h>`.
- Multithread coverage gated by `ZSTD_MULTITHREAD`.

Integration role:
- Acts as the central correctness stress harness for vendored zstd inside mold.
- Validates ABI-relevant behavior across context reset, dictionary attachment, magicless format, streaming/block APIs, parameter getters/setters, static contexts, skippable frames, multithreaded thread-pool reuse, and sequence APIs.
- Uses deterministic unit seeds (`basicUnitTests(0, ...)`) plus randomized fuzz seeds for broader coverage.

Risks:
- Heavy reliance on internal headers and deprecated/static-linking-only APIs makes it sensitive to upstream zstd refactors.
- Very large, stateful file; failures can be hard to localize despite good seed/test-number reporting.
- Many tests depend on exact size relationships or memory-sizing heuristics, so they can be brittle across implementation changes.
- Uses `assert()`, `abort()`, and `exit(1)` liberally; not a reusable library harness.
- Some paths are platform-conditional or expensive (`longUnitTests`, macOS malloc tests, MT tests).

Study notes:
- Read by layers: helpers/macros, targeted unit suites, long regression suites, then `fuzzerTests()` for randomized coverage.
- The file is especially useful for discovering edge-case expectations around dictionary lifecycle, parameter reset semantics, and frame-format compatibility.
- Note the deliberate validation of “same result under different API shapes” patterns: one-shot vs streaming, dict vs cdict, ordered vs disordered parameter setting, attached vs loaded dictionaries.

## `sources/mold/third-party/zstd/tests/gzip/Makefile`
Purpose: small test harness Makefile for gzip-compatibility shell tests against the zstd program fronted as `gzip`.

Important symbols/configuration:
- `PRGDIR = ../../programs` builds the main `zstd` binary.
- `export PATH := .:$(PATH)` ensures the local `gzip` symlink shadows system gzip.
- `all` enumerates selected shell tests; `test-gzip-env` is commented out and `help-version.sh` is not included here.
- Pattern rule `test-%: zstd` invokes `./test-driver.sh` with Automake-style `.log`/`.trs` outputs.
- OS gate: tests only enabled for a specific `uname` allowlist.

Dependencies:
- `../../programs` make targets.
- Local `test-driver.sh`.
- Shell test scripts named `*.sh`.
- Host tools: `ln`, `make`, shell, `uname`.

Integration role:
- Bridges the zstd CLI into a gzip-compatible test environment by symlinking `gzip -> ../../programs/zstd`.
- Produces TAP/Automake-adjacent artifacts (`.trs`, `.log`) expected by test infrastructure.

Risks:
- Test coverage is platform-limited by the `uname` filter; unsupported systems silently lack the `test-%` rule.
- PATH shadowing can hide accidental dependence on system `gzip`, but also makes debugging environment issues trickier.
- The selected `all` list is curated; unlisted scripts in the directory are not run by default.

Study notes:
- The core behavior is the `zstd` target plus local symlink creation.
- `clean` delegates to `$(PRGDIR)` and removes test result artifacts only.

## `sources/mold/third-party/zstd/tests/gzip/gzip-env.sh`
Purpose: regression test for the obsolete `GZIP` environment variable handling during decompression.

Important symbols/configuration:
- Sources `init.sh` and prepends current directory to `PATH` so local `gzip` wrapper is used.
- Builds a tiny fixture: plaintext `exp`, compressed file `in`, output `out`, stderr `err`.
- Reject list in `badopt` covers options that must not be accepted from `GZIP`.
- Accept list in `goodopt` covers benign/default-tuning flags that should still work.

Dependencies:
- Shared shell harness from `init.sh` (`framework_failure_`, `compare`, `Exit`, `path_prepend_`).
- `gzip` CLI behavior compatible with env-var parsing.

Integration role:
- Confirms zstd’s gzip emulation matches GNU gzip’s restricted treatment of `GZIP` env options, especially around safety-sensitive flags like output routing and force/decompress mode.

Risks:
- Depends on exact env-option parsing semantics.
- Only checks decompression path (`gzip -d`); compression-side env behavior is out of scope here.
- Comment notes it is intentionally not run by default.

Study notes:
- The script is mostly a policy test: “which env-provided options are legal”.
- Failures here likely indicate CLI-compatibility regressions rather than compression bugs.

## `sources/mold/third-party/zstd/tests/gzip/helin-segv.sh`
Purpose: regression test for a historical crash on malformed compressed input.

Important symbols/configuration:
- Creates a tiny handcrafted `helin.gz` payload from raw bytes.
- Expected decompressed output is two NUL bytes in `exp`.
- Runs `gzip -dc helin.gz` and compares exact output.

Dependencies:
- `init.sh` harness helpers.
- Local `gzip` executable on PATH.

Integration role:
- Ensures the gzip-compatible frontend safely handles a known problematic byte sequence instead of crashing.

Risks:
- Minimal fixture gives strong regression protection for one bug shape, but only for that exact decode path.
- Comment states it is not run by default.

Study notes:
- This is a classic “crasher corpus” test: tiny input, exact expected result, no broader fuzzing logic.

## `sources/mold/third-party/zstd/tests/gzip/help-version.sh`
Purpose: broad shell harness checking `--help`/`--version` behavior and basic invocation sanity across many command names, including gzip-related wrappers like `zcat`, `zdiff`, and `zgrep`.

Important symbols/configuration:
- Requires external env: `built_programs`, `VERSION`, `PACKAGE_BUGREPORT`.
- Sets many `expected_failure_status_*` values for `/dev/full` redirection cases and command-specific nonzero success conventions.
- Defines numerous `*_setup()` functions to create valid arguments per program.
- Uses a temp working directory and canned gzip fixtures (`zin.gz`, `bigZ-in.Z`, etc.).

Dependencies:
- `init.sh` harness helpers.
- A broader GNU-style tool suite in `built_programs`; this script is more generic than zstd-specific.
- Standard shell utilities: `env`, `sed`, `grep`, `mkdir`, `cp`, `rm`, `type`, `/dev/full`.

Integration role:
- Serves as a compatibility/packaging-style test script reused from GNU tooling, with zstd gzip wrappers participating as part of a larger executable set.
- Validates not just successful `--help`/`--version`, but also bug-report text presence, disk-full exit codes, locale handling, and minimal real-command operation.

Risks:
- Highly environment-sensitive: depends on many programs, expected exit codes, locale availability, `/dev/full`, and injected env vars.
- Much of the script targets non-gzip tools, so only part of it is directly relevant to zstd’s gzip mode.
- Not referenced by the provided `Makefile`, so it may be opt-in or used by another harness.

Study notes:
- For zstd-focused reading, prioritize `zcat_setup`, `gunzip_setup`, `zmore_setup`, `zless_setup`, `znew_setup`, `zgrep_setup`, and the generic `--help`/`--version` checks.
- The script doubles as documentation of expected CLI/packaging conventions.

## `sources/mold/third-party/zstd/tests/gzip/hufts.sh`
Purpose: regression test for invalid compressed data handling, specifically a historical misbehavior in gzip decompression.

Important symbols/configuration:
- Expected stderr text is normalized into `exp`.
- Runs `gzip -dc "$abs_srcdir/hufts-segv.gz"` and requires exit status `1`.
- Verifies stdout is empty and stderr matches after filename-prefix normalization with `sed`.

Dependencies:
- `init.sh` helpers and `abs_srcdir`.
- External fixture `hufts-segv.gz`.

Integration role:
- Protects the gzip frontend’s error reporting and failure mode on corrupt input, not just crash-freedom.

Risks:
- Depends on exact stderr wording after filename prefix stripping.
- External fixture content is not shown here, so only the harness behavior is visible.

Study notes:
- This script is stricter than a simple nonzero-exit test: it also constrains emitted output and user-facing diagnostics.

## `sources/mold/third-party/zstd/tests/gzip/init.cfg`
Purpose: tiny pre-initialization config sourced by `init.sh`.

Important symbols/configuration:
- `stderr_fileno_=9` redirects the harness’s notion of stderr to FD 9.

Dependencies:
- Assumes the surrounding test environment duplicates stderr onto FD 9, matching the comment about `exec 9>&2;` from `Makefile.am`’s `TESTS_ENVIRONMENT`.

Integration role:
- Aligns these shell tests with Automake/GNU test harness conventions for preserving stderr separately.

Risks:
- If the parent harness does not actually open FD 9, downstream diagnostics may misroute or fail.

Study notes:
- Small but important for understanding why the shell tests refer to framework helpers rather than raw stderr handling.
