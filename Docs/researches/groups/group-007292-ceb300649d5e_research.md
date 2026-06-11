## `sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-format/DummySubDir/OneTest.py`
Purpose: dummy GoogleTest-compatible executable for `lit.formats.GoogleTest`, with two modes: discovery via `--gtest_list_tests` and shard execution via `GTEST_*` environment variables. Key symbols/config are the hard-coded test list, JSON `output`/`dummy_output`, and shard gate on `GTEST_SHARD_INDEX == "0"`; shard 0 emits stdout/stderr plus a failing test and an `UNRESOLVED` result in JSON, other shards emit an empty suite. Depends only on `os`/`sys`; integration role is validating lit’s gtest discovery, sharding, JSON ingestion, stderr capture, skipped/unresolved/failure mapping, and nonzero shard exit handling. Risk/study note: behavior is intentionally brittle with strict argv/env validation, and the JSON is hand-written rather than produced by real gtest.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-format/lit.cfg`
Minimal suite config selecting `lit.formats.GoogleTest("DummySubDir", "Test")`. It binds the suite name `googletest-format` and tells lit to discover gtest binaries under `DummySubDir` whose names match the `"Test"` suffix rule. Integration role is purely configuration coverage for the GoogleTest format; risk is limited to name/suffix coupling.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-no-sharding/DummySubDir/OneTest.py`
Variant of the dummy gtest binary for `--no-gtest-sharding` coverage: discovery still requires `--gtest_list_tests`, but execution only requires `GTEST_OUTPUT` and always writes the full JSON once. Important details are the lack of `GTEST_TOTAL_SHARDS`/`GTEST_SHARD_INDEX` requirements and unconditional failing output for `subTestB`. It integrates with lit’s non-sharded gtest path and checks that a single binary invocation can still be exploded into per-subtest results. Risk/study note: same hand-authored JSON schema assumptions as the sharded version.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-no-sharding/lit.cfg`
Configures a `GoogleTest` suite named `googletest-no-sharding` over `DummySubDir` with `"Test"` suffix matching. Its role is to reuse the standard gtest discovery path while letting the command-line test disable sharding. No notable dependencies beyond `lit.formats`.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-prefix/DummySubDir/test_one.py`
Another dummy gtest binary, but designed to be discovered by filename prefix instead of suffix. Runtime behavior mirrors the sharded harness except shard selection keys off `GTEST_TOTAL_SHARDS == "1"` rather than shard index, so it can simulate a single visible binary under no-sharding mode. It exists to validate prefix-based discovery plus JSON result parsing. Risk/study note: the shard condition is test-specific and not realistic gtest behavior.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-prefix/lit.cfg`
Uses `lit.formats.GoogleTest("DummySubDir", test_suffix="", test_prefix="test_")` and names the suite `googletest-format`. Important configuration is that discovery is driven entirely by `test_prefix`. Integration role is coverage for prefix-based file matching in the gtest format.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-sanitizer-error/DummySubDir/OneTest.py`
Dummy gtest binary modeling the case where the JSON reports a passing subtest but the shard process exits nonzero, which lit interprets like a sanitizer/runtime failure. It lists one test, requires full sharding env, writes real JSON only for shard 0, and returns `exit_code = 1` after printing a passing run log. Integration role is verifying that lit can report both a passing subtest and a failing shard wrapper. Risk/study note: failure is synthetic and encoded only through the process exit code.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-sanitizer-error/lit.cfg`
Standard `GoogleTest("DummySubDir", "Test")` configuration for the sanitizer-error fixture. Its only job is to route the dummy binary through the normal gtest adapter. No hidden behavior beyond suite naming.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-timeout/DummySubDir/OneTest.py`
Purpose-built gtest fixture for per-test timeout behavior. Discovery exposes `QuickSubTest` and `InfiniteLoopSubTest`; execution requires sharding plus a pre-seeded `GTEST_FILTER`, then either writes quick JSON output or spins forever. Integration role is validating lit’s timeout enforcement around gtest subtests rather than whole binaries. Risk/study note: the infinite loop is a busy-spin, so it deliberately consumes CPU.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-timeout/lit.cfg`
Configures the timeout fixture with `GoogleTest("DummySubDir", "Test")`, forwards `gtest_filter` from lit params into `config.environment["GTEST_FILTER"]`, and optionally sets `lit_config.maxIndividualTestTime = 1`. Important integration point is that this suite can source timeout either from CLI or config. Risk/study note: it depends on the driver passing `gtest_filter`; otherwise the dummy executable will reject execution.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/ignore-fail/lit.cfg`
Plain `ShTest` suite over `.txt` files with `test_source_root`/`test_exec_root` set to `None`, meaning lit uses defaults around the input tree. It exists only to feed tests for `--ignore-fail`. No special dependencies or risky logic.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/lit-opts/lit.cfg`
Minimal `ShTest` config that appends a `%var` substitution from `lit_config.params.get("var", "default")`. Integration role is proving command-line and `LIT_OPTS` parameter injection reaches substitutions. Risk is limited to parameter naming collisions.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/lit.cfg`
Deliberately empty top-level `Inputs` config. Its role is defensive: prevent test discovery beneath `Inputs/` from accidentally loading a build-tree `lit.site.cfg`. Study note: this file is about discovery isolation, not execution behavior.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/lld-features/lit.cfg`
`ShTest` suite that initializes `lit.llvm`, prepends the current directory to `PATH`, and calls `lit.llvm.llvm_config.use_lld(use_installed=True)`. Important symbols are `config.llvm_tools_dir = ""`, `curdir`, and the Windows/Linux comment explaining paired `.exe`/non-`.exe` dummy files. Integration role is feature detection for LLD variants via `use_lld`. Risk/study note: behavior is path-sensitive and assumes dummy tool filenames in the directory are sufficient.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/malformed-test-times/lit.cfg`
Simple `.txt` `ShTest` suite used to exercise malformed `.lit_test_times.txt` handling. No special config beyond disabling explicit source/exec roots. Integration role is discovery-time error coverage.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/max-failures/lit.cfg`
Basic `.txt` `ShTest` fixture for `--max-failures`. It provides only suite naming and format selection. Risks are external to this config.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/max-retries-per-test/allow-retries-no-test_retry_attempts/lit.cfg`
Configures a `.py` `ShTest` suite and injects `%python` and `%counter` substitutions from lit params. It intentionally does not set `config.test_retry_attempts`, leaving per-file `ALLOW_RETRIES` and CLI max-retries to drive behavior. Integration role is precedence testing for retry limits.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/max-retries-per-test/allow-retries-no-test_retry_attempts/test.py`
Flaky test harness controlled by a persisted counter file. `# ALLOW_RETRIES: 8` is the important integrated-test keyword; the script succeeds only on the fourth execution by incrementing a file and exiting 1 until `num == 4`. Dependencies are `sys`/`os`; integration role is retry semantics across reruns. Risk/study note: state is externalized in the counter file, so cleanup is required for deterministic runs.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/max-retries-per-test/allow-retries-test_retry_attempts/lit.cfg`
Same base setup as the previous suite, but with `config.test_retry_attempts = 2`. Its purpose is to test interaction between file-local `ALLOW_RETRIES` and config-wide retry attempts. Study note: the intended precedence must be read from higher-level tests, not this file alone.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/max-retries-per-test/allow-retries-test_retry_attempts/test.py`
Same counter-based flaky script shape, but with `# ALLOW_RETRIES: 10`. Integration role is checking that a larger per-file allowance can override a smaller config-wide retry setting. Risk/study note: persistent counter semantics are the same as the other retry fixtures.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/max-retries-per-test/no-allow-retries-no-test_retry_attempts/lit.cfg`
Retry fixture with no `ALLOW_RETRIES` and no `config.test_retry_attempts`; only `%python` and `%counter` are injected. It exists to isolate CLI `--max-retries-per-test`. No hidden logic.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/max-retries-per-test/no-allow-retries-no-test_retry_attempts/test.py`
Counter-driven flaky script without retry metadata in the file. It succeeds on the fourth invocation and otherwise fails after incrementing the counter file. Integration role is checking that CLI retry policy alone can rescue a flaky test.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/max-retries-per-test/no-allow-retries-test_retry_attempts/lit.cfg`
Same `.py` `ShTest` fixture but with `config.test_retry_attempts = 9`. Purpose is config-level retry coverage when no file keyword is present. Dependencies are only `lit.formats` and lit params.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/max-retries-per-test/no-allow-retries-test_retry_attempts/test.py`
Same fourth-try-success counter harness used for config retry precedence. Integration role is to show config-wide retries can exceed CLI defaults. Risk is the same mutable counter file.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/max-time/lit.cfg`
Simple `ShTest` suite for both `.txt` and `.py`, adding `%{python}` from `sys.executable`. It exists to support overall `--max-time` testing with a Python-based sleeper. Risk/study note: the file uses `sys.executable` without importing `sys` in the visible snippet, so the surrounding lit execution environment must already provide `sys` or this config would error.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/max-time/slow.py`
Tiny helper that just sleeps for 60 seconds. Its only purpose is to create a long-running test in a portable way, especially for Windows-like environments lacking `/bin/sleep`. Integration role is overall suite timeout behavior.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/parallelism-groups/lit.cfg`
`ShTest` config that explicitly sets `lit_config.parallelism_groups["my_group"] = None` and assigns `config.parallelism_group = "my_group"`. This is a regression fixture for “group exists but has no limit yet” behavior. Study note: the TODO documents a missing validation/setter API in lit.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/pass-test-update/lit.cfg`
Configures a `.test` `ShTest` suite, extends `sys.path` with the local directory, imports `should_not_run`, and appends it to `lit_config.test_updaters`. Integration role is to verify updater invocation rules under `--update-tests`. Risk/study note: updater registration is global-ish through `lit_config`, so ordering matters.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/pass-test-update/should_not_run.py`
Single function `should_not_run(foo, bar, baz)` that always raises. It is intentionally hostile so tests can prove the updater is only called in failure/update paths where expected. No dependencies beyond Python exceptions.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/per-test-coverage-by-lit-cfg/lit.cfg`
`ShTest` fixture that optionally chooses external vs internal shell from a lit param, injects a preamble command using `%{python}` and `FileCheck`, and sets `lit_config.per_test_coverage = True`. Important integration point is that coverage is enabled from config rather than CLI. Risk/study note: it uses `eval()` on a parameter string for `execute_external`, which is acceptable here only because this is a controlled test fixture.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/per-test-coverage-by-lit-cfg/per-test-coverage-by-lit-cfg.py`
Simple script that prints `LLVM_PROFILE_FILE` from the environment. Its two `RUN:` lines plus the config preamble let lit verify that each command gets a unique `.profraw` suffix. Integration role is environment injection coverage, not application logic.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/per-test-coverage/lit.cfg`
Near-identical to the previous config, except it does not enable coverage in config and instead expects the CLI `--per-test-coverage` flag. It still sets up `execute_external` and preamble commands. Study note: again uses `eval()` on a parameter.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/per-test-coverage/per-test-coverage.py`
Prints the active `LLVM_PROFILE_FILE` environment variable and checks naming via `FileCheck`. It exists solely to expose injected per-command coverage filenames. No dependencies beyond `os`.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/print-relative-path/lit.cfg`
Minimal `.txt` `ShTest` suite for relative-path output formatting tests. No special substitutions or environment. Integration role is printer behavior only.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/progress-bar/lit.cfg`
Minimal `.txt` `ShTest` suite for progress bar output tests. No configuration beyond naming and format. It relies on test contents, not config logic.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/py-config-discovery/lit.site.cfg.py`
Site config that sets `test_exec_root` to its own directory, points `test_source_root` at sibling `discovery`, then delegates to that suite’s `lit.cfg` with `lit_config.load_config`. Purpose is validating `.py`-suffixed config discovery and exec-root/source-root decoupling. Risk/study note: all path math is relative to the site config location.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/reorder/lit.cfg`
Basic `.txt` `ShTest` fixture for recorded timing reorder behavior. No special config beyond default roots disabled. Integration role is with `.lit_test_times.txt`.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/show-result-codes/lit.cfg`
Plain `ShTest` fixture for verifying `--show-pass`, `--show-unsupported`, and similar result-category printers. No special dependencies. The interesting behavior is entirely in the driver flags.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/show-used-features/lit.cfg`
Minimal `.txt` `ShTest` suite used to exercise feature-reporting output. No custom configuration. It serves as a container for tests with requirements/unsupported/xfail markers.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-cat/lit.cfg`
Standard `.txt` `ShTest` suite with `%{python}` substitution. Integration role is testing lit’s internal `cat` builtin and its diagnostics. Risk/study note: like several other configs here, it references `sys.executable` without importing `sys` in the snippet.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-define/lit.cfg`
Rich `ShTest` config for DEFINE/REDEFINE testing. Important symbols are `execute_external=False`, a carefully ordered set of `config.substitutions.insert(0, ...)` entries for recursive/global substitutions, ambiguous-pattern fixtures that DEFINE/REDEFINE should reject, duplicate exact matches, and optional `config.recursiveExpansionLimit` from a param. Integration role is core substitution parsing and expansion-order coverage. Risk/study note: ordering is the point of the file; changing insertion order would change semantics.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-env-negative/lit.cfg`
`.txt` `ShTest` fixture with environment seeds `FOO=1`, `BAR=2`, `QUX=3` and `%{python}` substitution. It exists to verify invalid `env` builtin usages still fail in predictable ways. No nontrivial dependencies.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-env-path/lit.cfg`
Minimal `.txt` `ShTest` suite with `%{python}` substitution for testing `env PATH=...` behavior. Its role is mostly to provide the shell fixture. No special risks.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-env-path/test.sh`
Tiny shell script that prints a fixed token. Integration role is proving the `PATH` environment set by lit’s `env` builtin is actually used to resolve executables. No dependencies beyond `/bin/sh`.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-env-positive/lit.cfg`
Same environment-seeded `ShTest` setup as the negative env fixture, but used for passing cases. Important config is the predefined `FOO`/`BAR`/`QUX` environment and `%{python}` substitution. No hidden behavior.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-export/lit.cfg`
Minimal `.txt` `ShTest` fixture for `export` builtin tests. It has no extra substitutions or environment. Integration role is parser/executor behavior for `export`.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-external-shell-kill/lit.cfg`
Very small config forcing `ShTest(execute_external=True)` and naming the suite. Purpose is to test external shell job-control edge cases. No other dependencies.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-format-argv0/lit.cfg`
Standard `ShTest` config with `.txt` suffixes and `config.target_triple = "x86_64-unknown-unknown"`. Integration role is argv[0] handling for shell commands such as `[`. No special risks beyond platform sensitivity.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-format/external_shell/lit.local.cfg`
Local override that switches the subdirectory to `ShTest(execute_external=True)`. It exists so the parent suite can cover both internal and external shell modes. No other logic.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-format/external_shell/write-bad-encoding.py`
Writes raw bytes with an invalid/incomplete UTF-8 sequence to stdout via `sys.stdout.buffer` if available. Integration role is ensuring lit can sanitize or at least print failing output without crashing on encoding errors. Risk/study note: output is intentionally malformed.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-format/external_shell/write-control-chars.py`
Prints ANSI escape/control characters and exits with status 1. It is used to verify output escaping/sanitization in failure reports and XUnit output. Dependency is only `sys`; the `from __future__` import keeps Py2-era compatibility semantics in old branches.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-format/lit.cfg`
Core `ShTest` fixture for many shell-format tests. Important config includes target triple feature publication, an extra available feature `a-present-feature`, and `%{python}` substitution. Integration role is broad: requirements, unsupported/XFAIL expression handling, shell mode coverage, and XML output. Risk/study note: target triple and features are hard-coded because the tests match exact strings.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-format/unsupported_dir/lit.local.cfg`
Local config that simply sets `config.unsupported = True`. It exists to verify directory-local unsupported marking. No dependencies.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-glob/lit.cfg`
Minimal `.txt` `ShTest` suite with `%{python}` substitution for glob-expansion tests. The interesting behavior is in shell command handling, not config. No special risks.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-if-else/lit.cfg`
`ShTest` fixture that adds available feature `feature` and substitution `%{sub} -> ok`. Purpose is testing `RUN:`-time conditional parsing such as `IF`/`ELSE` forms in test files. Dependencies are only `lit.formats`.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-inject/lit.cfg`
Config defines `preamble_commands = ['echo "THIS WAS"', 'echo\n"INJECTED"']` and passes them into `ShTest`. Integration role is testing preamble command injection, including multi-line commands and their trace formatting. Risk/study note: one preamble deliberately contains a newline to force parser/executor edge behavior.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-keyword-parse-errors/lit.cfg`
Very small `.txt` `ShTest` suite for integrated-test keyword parse error coverage. It omits explicit roots and extra substitutions. The important behavior comes from malformed directives in test files.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-not-posix/fail-signal.py`
Portable crash helper that sends `SIGABRT` to itself via `os.kill(os.getpid(), signal.SIGABRT)`. Integration role is verifying lit’s `not` command handles signal-based termination distinctly from ordinary exit codes. POSIX-only by construction.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-not-posix/lit.cfg`
Basic `.txt` `ShTest` suite with `%{python}` substitution. It exists only to host the signal-crash helper and associated `not` tests. No special logic.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-not/fail.py`
Helper script that prints selected environment variables through `print_environment.execute()` and exits 1. It is used to test `not` inversion over failing external commands. Dependency is the sibling helper module.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-not/fail2.py`
Same as `fail.py` but exits with status 2. Its role is checking lit preserves distinct nonzero exit codes through `not` logic. No additional dependencies.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-not/lit.cfg`
Standard `.txt` `ShTest` fixture with `%{python}` substitution. It exists to exercise the `not` builtin across many parser/executor cases. No custom environment.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-not/pass.py`
Environment-printing helper that exits successfully. It complements the failing helpers to validate odd/even nesting of `not` and `!`. No logic beyond delegating to `print_environment.execute()`.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-not/print_environment.py`
Defines `execute()` to print `FOO` and `BAR`, using `[undefined]` when absent. Integration role is surfacing environment state under combinations of `env` and `not`. No risks beyond stdout formatting dependence.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-output-printing/lit.cfg`
Internal-shell `ShTest` fixture with `%{python}` substitution via f-string. It exists to test verbose output rendering and truncation in failure reports. No external-shell variability.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-output-printing/write-a-lot.py`
Writes the same line 1000 times to stdout. Purpose is to trigger lit’s output truncation path when redirected output is displayed in failure logs. No dependencies beyond `sys`.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-pushd-popd/lit.cfg`
Minimal internal-shell `ShTest` fixture for `pushd`/`popd` builtins. It intentionally avoids external shell portability issues. No special config.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-readfile/lit.cfg`
Config decides between internal and external shell using `LIT_USE_INTERNAL_SHELL` and `lit.util.pythonize_bool`, adds `%{python}`, and strips `fake-externals` from `PATH` in external-shell mode so real `mkdir` is used. Purpose is to test `%{readfile:...}` substitution in both execution modes. Risk/study note: behavior depends on ambient `PATH` contents and the env var.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-recursive-substitution/does-not-substitute-no-limit/lit.cfg`
Defines a chain of substitutions `%rec5 -> %rec4 -> ... -> STOP` but does not set `recursiveExpansionLimit`. Integration role is proving lit leaves substitutions non-recursive by default. No dependencies beyond `lit.formats`.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-recursive-substitution/does-not-substitute-no-limit/test.py`
Single `RUN:` line `echo %rec5`. It is a minimal observation point for whether recursive substitution occurs. No executable Python logic.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-recursive-substitution/does-not-substitute-within-limit/lit.cfg`
Same substitution chain as above, but with `config.recursiveExpansionLimit = 2`. Purpose is to force a recursion-limit failure before `%rec5` can fully collapse. Risk/study note: this is a configuration validation fixture.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-recursive-substitution/does-not-substitute-within-limit/test.py`
Again just `# RUN: echo %rec5`. It pairs with the low recursion limit to trigger UNRESOLVED behavior. No runtime code.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-recursive-substitution/escaping/lit.cfg`
Defines `%rec1 -> %%s` and `%rec2 -> %rec1`, with recursion limit 5. Integration role is ensuring recursive substitution respects `%` escaping instead of over-expanding into format-style tokens. No special dependencies.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-recursive-substitution/escaping/test.py`
`# RUN: echo %rec2 %%s %%%%s` is the observation string for escape behavior. It is intentionally tiny and declarative. No runtime Python code.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-recursive-substitution/negative-integer/lit.cfg`
Sets `config.recursiveExpansionLimit = -4`, which is intentionally invalid. Purpose is config validation coverage for non-negative enforcement. No execution logic.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-recursive-substitution/negative-integer/test.py`
Just `# RUN: true`, serving only to let the invalid config be loaded. It does not contribute behavior itself.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-recursive-substitution/not-an-integer/lit.cfg`
Sets `config.recursiveExpansionLimit = "not-an-integer"`. This is the string-typed invalid-value fixture for recursive substitution config checking. No other behavior.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-recursive-substitution/not-an-integer/test.py`
Single `RUN: true` placeholder used only to enter the suite. No runtime code.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-recursive-substitution/set-to-none/lit.cfg`
Explicitly sets `config.recursiveExpansionLimit = None`, validating that `None` is accepted as “disabled/unlimited” rather than erroring. No other special config.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-recursive-substitution/set-to-none/test.py`
Placeholder `RUN: true` file. It exists only so the config can be exercised. No logic.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-recursive-substitution/substitutes-within-limit/lit.cfg`
Same `%rec1`...`%rec5` chain, but with recursion limit 5 so full collapse to `STOP` should succeed. Integration role is the positive counterpart to the low-limit fixture. No extra dependencies.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-recursive-substitution/substitutes-within-limit/test.py`
Minimal `RUN: echo %rec5` probe for successful recursive expansion. No runtime Python logic.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-run-at-line/external-shell/lit.local.cfg`
Overrides the suite to external shell and adds substitution `%{cmds-with-newlines}` containing a multi-line pipeline plus `false`. Purpose is testing how RUN-line locations are annotated when substitutions themselves inject newlines. No dependencies beyond `lit.formats`.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-run-at-line/internal-shell/lit.local.cfg`
Internal-shell analogue of the previous local config, with the same `%{cmds-with-newlines}` payload. It exists so the same logical test can compare tracing differences between shell backends. No extra logic.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-run-at-line/lit.cfg`
Bare suite config that only sets name and `.txt` suffixes. The shell mode is provided by local configs beneath it. Integration role is line-number reporting for RUN directives.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-shell-symlinks/lit.cfg`
Minimal `.txt` `ShTest` suite used for internal-shell symlink behavior. No substitutions or environment tweaks. The interesting behavior is in the tests and filesystem setup.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-shell/check_args.py`
Uses `argparse` to capture `--my_arg/-a`, then prints `ERROR` only on Windows when the arg equals `/dev/null`; otherwise prints `OK`. Integration role is checking argument preservation and special-path handling under shell parsing. Risk/study note: platform check is hard-coded with `platform.system()`.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-shell/lit.cfg`
Core internal-shell fixture with `%{python}` substitution. It is the main test suite for lit’s builtin shell implementation. No custom features beyond naming.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-shell/write-to-stderr.py`
Writes one fixed line to stderr and flushes. Purpose is verifying stderr capture and display ordering. No dependencies beyond `sys`.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-shell/write-to-stdout-and-stderr.py`
Writes one line to stdout and one to stderr with explicit flushes. Integration role is checking mixed-stream handling and ordering in lit’s shell runner. No additional logic.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-timeout/infinite_loop.py`
A single `RUN:` line plus a busy infinite loop. Purpose is to create a test that only terminates through lit timeout/cancellation. Risk/study note: like the gtest timeout fixture, it intentionally burns CPU.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-timeout/lit.cfg`
More involved timeout suite config. It chooses internal vs external shell from param `external`, optionally sets `lit_config.maxIndividualTestTime` from `set_timeout`, establishes source/exec roots, reconstructs `PYTHONPATH` to include the parent tests directory and any user/config PYTHONPATH, and adds `%{python}`. Integration role is exhaustive timeout behavior testing under both shell backends. Risk/study note: environment composition is deliberate so helper imports continue to work even under lit’s cleaned environment.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-timeout/short.py`
Simple short-running script that prints `short program`. It is the positive control for timeout tests. No dependencies beyond Python itself.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-ulimit-nondarwin/lit.cfg`
Internal-shell `.txt` `ShTest` fixture with `%{python}` substitution for `ulimit` options specific to non-Darwin POSIX systems. Integration role is resource-limit builtin coverage. No extra environment.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-ulimit/lit.cfg`
Similar internal-shell fixture for general `ulimit` behavior, again adding `%{python}`. Purpose is validating RLIMIT manipulation from lit’s shell builtins. No unusual config.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-ulimit/print_limits.py`
Prints `RLIMIT_AS`, `RLIMIT_NOFILE`, `RLIMIT_STACK`, and `RLIMIT_FSIZE` via `resource.getrlimit`. Integration role is observing side effects of `ulimit` commands in test scripts. POSIX dependency is explicit through the `resource` module.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-umask/lit.cfg`
Internal-shell `ShTest` config that marks `system-windows` as an available feature when on Windows/Cygwin. Purpose is testing `umask` builtin behavior and platform gating. Risk/study note: the suite intentionally branches on platform availability.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/standalone-tests-with-excludes/lit.cfg`
Enables `config.standalone_tests = True` but also sets `config.excludes = [".test"]`. Integration role is negative coverage: lit should reject standalone suites that also use discovery-time excludes. No other logic.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/standalone-tests-with-suffixes/lit.cfg`
Another invalid standalone-suite config, this time combining `standalone_tests = True` with `suffixes = [".txt"]`. It exists to verify lit rejects suffix-based discovery in standalone mode. No dependencies.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/standalone-tests/lit.cfg`
Minimal valid standalone-suite config: `config.test_format = ShTest()` and `config.standalone_tests = True`. Integration role is ensuring direct file execution works without ordinary test discovery. No custom roots or suffixes.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/test-data-micro/dummy_format.py`
Custom `FileBasedTest` implementation reading INI files via `configparser` and producing a `lit.Test.Result` with metrics plus multiple micro-results. Important symbols are `execute`, `result_code`, `result_output`, `addMetric`, and `addMicroResult`; metrics are built from `eval(value_str)` into `IntMetricValue`/`RealMetricValue`. Integration role is testing lit support for micro test results in text/JSON/ResultDB outputs. Risk/study note: `eval()` is unsafe in general but acceptable in controlled fixture input.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/test-data-micro/lit.cfg`
Adds the local directory to `site` import paths, imports `dummy_format`, and uses `DummyFormat()` for `.ini` files. It sets roots to `None` and `target_triple = None`. Integration role is plugging the custom format into lit’s discovery/execution flow.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/test-data-micro/micro-tests.ini`
INI data file describing a passing result with numeric metrics and three micro-tests, each sharing the same micro metrics. It is not executable code but is the ABI/schema input consumed by `dummy_format.py`. Risk/study note: the schema sections `[global]`, `[results]`, `[micro-tests]`, and `[micro-results]` are part of the fixture contract.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/test-data/dummy_format.py`
Custom `FileBasedTest` that loads INI-backed metrics and uses `lit.Test.toMetricValue` to convert `int`, `float`, and `str` values, with assertions checking the returned metric classes/formatters. Integration role is validating lit’s generic metric conversion and output handling for normal test-level metrics. Risk/study note: like the micro variant, it uses `eval()` on fixture data.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/test-data/lit.cfg`
Adds the directory to `site`, imports the dummy format, and binds it to `.ini` tests under suite `test-data`. Purpose is wiring the custom metric-producing format into lit. No special risks.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/test-data/metrics.ini`
Fixture data file describing a passing test with integer, float, and string metrics. It exercises the `toMetricValue` type dispatch in the custom format. The visible schema is `[global]` and `[results]`.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/test_retry_attempts/lit.cfg`
Defines a `.py` `ShTest` suite with `config.test_retry_attempts = 5` and `%python`/`%counter` substitutions. Integration role is baseline config-wide retry behavior when no `ALLOW_RETRIES` keyword is present. No extra dependencies.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/test_retry_attempts/test.py`
Same persisted-counter flaky script used across retry fixtures, succeeding on the fourth run. It exists to prove config-based retry attempts can convert initial failures into a pass. Risk is the same externally managed counter file.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/testrunner-custom-parsers/lit.cfg`
Defines a trivial `TestParserFormat` subclass of `FileBasedTest` whose `execute` always returns `lit.Test.PASS, ""`. Integration role is not result behavior but discovery: it provides a test object for unit tests around `IntegratedTestKeywordParser`. No risky logic.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/time-tests/lit.cfg`
Minimal `.txt` `ShTest` suite for time-recording and histogram output tests. No extra config. Its role is with `.lit_test_times.txt` generation.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/timeout-hang/lit.cfg`
Simple `.txt` `ShTest` suite used by the timeout-hang regression. No special config beyond naming and default roots. The interesting behavior is in the driver test.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/unittest-adaptor/lit.cfg`
Minimal `.txt` `ShTest` suite used to validate lit’s `unittest` adapter. No special substitutions or environment. It serves only as sample input to `lit.LitTestCase.load_test_suite`.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/unparsed-requirements/test.py`
Pure integrated-test metadata fixture with `REQUIRES`, `UNSUPPORTED`, `XFAIL`, and empty `RUN:`. Purpose is exercising parser behavior that appends directive-derived requirements to preexisting `test.requires`, `test.unsupported`, and `test.xfails`. There is no runtime code.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/use-llvm-tool-required/lit.cfg`
LLVM-aware `ShTest` config that sets `config.llvm_tools_dir` to its own directory, initializes `lit.llvm`, then calls `use_llvm_tool("found", required=True)` and `use_llvm_tool("not-found", required=True)`. Integration role is verifying required-tool lookup emits a fatal error when absent. Dependencies are `lit.util.abs_path_preserve_drive` and `lit.llvm`.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/use-llvm-tool/lit.cfg`
Comprehensive tool-resolution fixture. It sets `config.llvm_tools_dir` to a `build` directory, initializes `lit.llvm`, seeds custom env vars and `PATH`, then calls `use_llvm_tool` across ten cases covering env search, build-dir search, PATH fallback, explicit search paths, and `use_installed=True`. Integration role is lookup precedence coverage. Study note: the `paths` list for cases 9/10 intentionally overrides the default search dir.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/verbosity/lit.cfg`
Plain `.txt` `ShTest` suite that additionally emits one debug log, one note, and one warning during config loading. Its role is validating verbosity/diagnostic filtering in lit output. No runtime test behavior beyond that.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/xfail-cl/a/lit.cfg`
Simple suite config naming the nested suite `top-level-suite :: a` and using `.txt` `ShTest`. It is part of command-line XFAIL/UNSUPPORTED path-matching tests. No extra config.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/xfail-cl/b/lit.cfg`
Same as the sibling suite, but named `top-level-suite :: b`. It exists so command-line path-based expectations can distinguish nested suites. No hidden behavior.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/xfail-cl/lit.cfg`
Top-level `ShTest` suite named `top-level-suite`. Purpose is hosting direct file tests for command-line unsupported/XFAIL selection. Minimal configuration only.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/xunit-output/bad&name.ini`
INI fixture describing a failing test whose output contains XML-sensitive characters like `&`, `<`, `>`, `]]>`, and quotes. Integration role is escaping/sanitization coverage for XUnit emission. Schema matches the custom `dummy_format`.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/xunit-output/dummy_format.py`
Custom `FileBasedTest` for XUnit output tests. It builds a result from INI data, optionally appends `required_feature` to `test.requires`, and parses numeric metrics via `eval()`. Integration role is validating XUnit handling of passes, unsupported tests, excluded tests, feature-gated tests, and XML escaping. Risk/study note: `eval()` is again fixture-only and not production-safe.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/xunit-output/excluded.ini`
Fixture INI marking a test as `EXCLUDED` with no metrics. It exists to verify excluded tests are treated specially in XUnit output. The output text `not shown` is part of the serialized result contract.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/xunit-output/lit.cfg`
Adds the directory to `site`, imports the XUnit dummy format, and configures a `.ini` suite named `test-data`. It wires the INI-backed test-result generator into lit. No extra behavior.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/xunit-output/missing_feature.ini`
INI fixture whose result code is `UNSUPPORTED` and which declares `required_feature = dummy_feature`. Integration role is checking how XUnit represents unsupported tests due to missing required features. No runtime logic.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/xunit-output/pass.ini`
Simple passing INI fixture with no metrics. It serves as a baseline XUnit testcase serialization input. No complexities.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/xunit-output/unsupported.ini`
INI fixture explicitly marked `UNSUPPORTED`. Purpose is distinguishing generic unsupported from feature-missing unsupported in XML output. No metrics or code.

## `sources/llvm-project/llvm/utils/lit/tests/allow-retries.py`
Driver test for retry behavior. It uses `%{lit}` and multiple fixture suites to verify `ALLOW_RETRIES`, `config.test_retry_attempts`, `--max-retries-per-test`, and per-test coverage interaction, checking exact status labels like `FLAKYPASS` and attempt counters with `FileCheck`. Integration role is high-level policy precedence coverage. Study note: it also guards against retry-related script reprocessing bugs such as duplicated `%dbg(...)` or accumulated coverage exports.

## `sources/llvm-project/llvm/utils/lit/tests/boolean-parsing.py`
One-line regression test invoking `python -m lit.BooleanExpression`. Purpose is delegating validation to lit’s BooleanExpression module self-tests. No internal logic here.

## `sources/llvm-project/llvm/utils/lit/tests/custom-result-category.py`
High-level test for `lit.main.add_result_category()` extension API. It runs a fixture suite and checks custom result category labels, summary buckets, and absence of default passed-test headings. Integration role is result-category extensibility, not shell behavior.

## `sources/llvm-project/llvm/utils/lit/tests/diff-test-update-retry-default-verbosity.py`
Scenario test for `--update-tests` with retrying split-file updates under default verbosity. It copies fixture inputs to a temp directory, runs lit, diffs updated files against expected outputs, and checks attempt-by-attempt update logs. Integration role is verifying that retries can progressively repair multiple expected slices and that final summaries distinguish fixed vs failed tests. Risk/study note: correctness depends on exact output wording and retry counts.

## `sources/llvm-project/llvm/utils/lit/tests/diff-test-update-retry-failed-or-flaky.py`
Same core scenario as above, but runs with `--test-output=failed-or-flaky` and additionally checks failure blocks include `Exit Code: 0` for fixed tests and verbose failure headers for unresolved ones. Purpose is printer-policy coverage for update/retry runs. No independent runtime logic.

## `sources/llvm-project/llvm/utils/lit/tests/diff-test-update-retry-quiet.py`
Quiet-mode variant of the diff-update-retry scenario. It verifies that `-q` suppresses `FIXED` output while still showing details for failed tests. Integration role is verbosity filtering under auto-update retries.

## `sources/llvm-project/llvm/utils/lit/tests/diff-test-update-retry.py`
Verbose `-v` variant of the same retrying diff-update scenario. It checks full failure banners and update traces. Together with the other variants, it exercises how test-updater retries are surfaced to users.

## `sources/llvm-project/llvm/utils/lit/tests/diff-test-update.py`
Broader `--update-tests` integration test. It copies multiple `.in` fixtures to `.test`, runs lit with `-v`, diffs rewritten tests to golden `.out` files, and checks stderr/stdout notes about copied output targets, ambiguous source/target deduction, split-comment handling, and whitespace-in-filename cases. Integration role is validating update-diff heuristics and file rewriting. Risk/study note: path parsing and exact message text are central here.

## `sources/llvm-project/llvm/utils/lit/tests/discovery.py`
Large top-level discovery regression test. It covers basic suite discovery, config-map discovery, direct-file inputs, `.py` site configs, exec-root/source-root decoupling, standalone-test constraints, multi-test-per-file discovery, in-tree exec-discovery recursion avoidance, and empty-input error cases. Dependencies are lit CLI behavior and `FileCheck`; integration role is essentially the discovery contract for lit. Study note: many checks are about exact debug diagnostics, so config load ordering matters.

## `sources/llvm-project/llvm/utils/lit/tests/escape-color.py`
Small regression that runs lit on a color-output fixture, trims path/timing-sensitive lines with `tail`/`head`, and diffs against expected escaped output. Purpose is ensuring ANSI/control sequences are normalized in emitted test logs. No code beyond harness commands.

## `sources/llvm-project/llvm/utils/lit/tests/filter-failed-delete.py`
Tests `--filter-failed` behavior when a previously failing test file has been deleted. It clones a fixture tree, runs lit once to record failures, removes `fail.txt`, reruns with `--filter-failed`, and checks selection counts. Integration role is stale-failure-record handling.

## `sources/llvm-project/llvm/utils/lit/tests/filter-failed-rerun.py`
Regression for `--filter-failed` not re-running tests that have since passed. It mutates a copied fixture so `fail.txt` becomes passing, reruns full lit, then verifies `--filter-failed` excludes it. Purpose is persistence semantics for prior-failure tracking.

## `sources/llvm-project/llvm/utils/lit/tests/filter-failed.py`
Baseline `--filter-failed` test. It seeds new pass/fail files after an initial run and checks that only previously failing/unresolved/xpass tests are rerun, with proper “Excluded” accounting in the summary. Integration role is selection logic for persisted failure state.

## `sources/llvm-project/llvm/utils/lit/tests/googletest-cmd-wrapper.py`
High-level regression for GoogleTest command-wrapper support. It expects a single PASS from a wrapped `OneTest.exe` subtest. Integration role is ensuring command wrappers do not break gtest enumeration/execution.

## `sources/llvm-project/llvm/utils/lit/tests/googletest-crash.py`
Tests gtest shard crash handling. It expects a shard-level FAIL, printed shard command, partial gtest output, absence of JSON output file, and final failed-test summary keyed by shard/subtest path. Integration role is robustness when a gtest shard crashes before producing JSON.

## `sources/llvm-project/llvm/utils/lit/tests/googletest-detect-duplicate.py`
Ensures the same gtest binary is not added twice during discovery and that lit emits a warning when duplicate addition is attempted. Purpose is deduplication behavior under repeated input paths or discovery overlap. Checks both stderr warning and final PASS count.

## `sources/llvm-project/llvm/utils/lit/tests/googletest-discovery-failed.py`
Regression for error reporting when gtest test-list discovery fails. It expects a synthetic failed test named `failed_to_discover_tests_from_gtest`. Integration role is surfacing discovery failures as test results rather than silent omissions.

## `sources/llvm-project/llvm/utils/lit/tests/googletest-format-respect-gtest-sharding-env-vars.py`
Checks that ambient `GTEST_TOTAL_SHARDS=1` and `GTEST_SHARD_INDEX=0` are preserved by lit’s gtest runner instead of being overwritten. Important output assertion is the exact `Script(shard)` environment line. Integration role is env-respect behavior in the gtest adapter.

## `sources/llvm-project/llvm/utils/lit/tests/googletest-format.py`
Main GoogleTest format integration test. It verifies shard command composition, random seed propagation, per-subtest reruns through `--gtest_filter`, stderr capture, failure text extraction from JSON, unresolved-result mapping, and final pass/skip/unresolved/fail counts. This is the primary contract test for lit’s gtest JSON ingestion path.

## `sources/llvm-project/llvm/utils/lit/tests/googletest-no-sharding.py`
High-level test for `--no-gtest-sharding`. It expects a single binary-level FAIL record, a non-sharded shard command without `GTEST_TOTAL_SHARDS`/`GTEST_SHARD_INDEX`, and the same subtest-level pass/skip/unresolved/fail accounting. Integration role is the no-sharding execution mode of the gtest adapter.

## `sources/llvm-project/llvm/utils/lit/tests/googletest-prefix.py`
Tests prefix-based gtest binary discovery. It runs with `--no-gtest-sharding --show-tests` and checks that `DummySubDir/test_one.py` is listed as an available test. Purpose is discovery pattern configuration coverage.

## `sources/llvm-project/llvm/utils/lit/tests/googletest-sanitizer-error.py`
High-level regression for the case where a gtest shard’s JSON says the subtest passed but the process exits 1. It checks that lit reports both one passed subtest and one failed shard-level test. Integration role is mapping nonzero shard exit to failure without losing successful subtests.

## `sources/llvm-project/llvm/utils/lit/tests/googletest-timeout.py`
Comprehensive gtest timeout test gated by `lit-max-individual-test-time`. It checks CLI timeout, config-file timeout, successful quick execution under large timeout, and command-line override of config timeout, all against the gtest subtest adapter. Integration role is timeout enforcement on gtest subtests rather than whole binaries.

## `sources/llvm-project/llvm/utils/lit/tests/ignore-fail.py`
High-level test that `--ignore-fail` forces exit status 0 while leaving failure reporting intact. It compares normal and ignore-fail runs against identical output summaries. Purpose is CLI exit-code policy, not test execution semantics.

## `sources/llvm-project/llvm/utils/lit/tests/lit-opts.py`
Regression for `LIT_OPTS` parsing and precedence. It proves empty/redundant `LIT_OPTS` has no effect, then checks that `LIT_OPTS` can override CLI verbosity/show-all behavior and pass quoted `-Dvar=...` values through to substitutions. Integration role is env-to-CLI option parsing.

## `sources/llvm-project/llvm/utils/lit/tests/lit.cfg`
Main lit test-suite configuration. Important pieces: internal-shell `ShTest`, `.py` suffixes, exclusion of `Inputs`, dynamic `PYTHONPATH` setup so tests can import `lit`, `PYTHONNOUSERSITE=1` to avoid user-installed lit shadowing, `%{lit}` and `%{lit-no-order-opt}` substitutions that force stable ordering and clear `FILECHECK_OPTS`, optional coverage env setup, feature detection for per-test timeout support via a subprocess probe, platform feature fallbacks when `llvm_config` is absent, and prepending `Inputs/fake-externals` to `PATH` to ensure lit’s internal builtins are used. Integration role is the backbone of the whole lit self-test suite. Risk/study note: many tests depend on the exact substitutions and environment sanitization defined here.

## `sources/llvm-project/llvm/utils/lit/tests/lit.site.cfg.in`
CMake/configure-time site config template. It fills in tool/source/build roots, initializes `lit.llvm`, and then delegates to the main `lit.cfg`. Integration role is build-tree execution of lit tests. Risk/study note: all `@VAR@` placeholders are generator-substituted, so this file is partly schema rather than executable source as checked into git.

## `sources/llvm-project/llvm/utils/lit/tests/lld-features.py`
Small CLI-level test showing that `use_lld` feature discovery finds four variants. Purpose is summary-count validation for the `Inputs/lld-features` config. No additional runtime logic.

## `sources/llvm-project/llvm/utils/lit/tests/malformed-test-times.py`
Regression that copies malformed timing data into `.lit_test_times.txt`, runs lit without ordering overrides, and checks for a fatal diagnostic instructing the user to remove the file. Integration role is discovery-time robustness against corrupt timing caches.

## `sources/llvm-project/llvm/utils/lit/tests/max-failures.py`
High-level test for `--max-failures`. It covers default behavior, stopping after 1 or 2 failures, and rejecting `--max-failures=0`. Integration role is scheduler/summary behavior under early termination.

## `sources/llvm-project/llvm/utils/lit/tests/max-time.py`
Simple overall-suite timeout regression. It runs the `Inputs/max-time` suite with `--max-time=5` and expects one skipped and one passed test with a timeout message. Purpose is whole-run timeout behavior rather than per-test cancellation.

## `sources/llvm-project/llvm/utils/lit/tests/parallelism-groups.py`
Checks that assigning a test to a parallelism group whose configured limit is `None` does not crash and still allows parallel execution. It validates both output worker count and successful passes. Integration role is group bookkeeping.

## `sources/llvm-project/llvm/utils/lit/tests/pass-test-update.py`
Regression for `--update-tests --ignore-fail` with a test updater that should only run on failure-like cases. It checks that the updater exception is surfaced for an unresolved failing test, while pass/pass-silent/XFAIL succeed normally and XPASS is still treated as a failing condition with detailed output. Integration role is updater invocation policy and failure rendering.

## `sources/llvm-project/llvm/utils/lit/tests/per-test-coverage-by-lit-cfg.py`
High-level test for config-driven per-test coverage. It runs both internal and external shell variants with `-a`, checks the command output stream name, and verifies unique `LLVM_PROFILE_FILE` exports for preamble plus each `RUN:` line. Integration role is coverage instrumentation injection.

## `sources/llvm-project/llvm/utils/lit/tests/per-test-coverage.py`
Same style of regression as the previous file, but for CLI-driven `--per-test-coverage`. It verifies three unique coverage filenames appear in the command trace. Purpose is command-line enablement path.

## `sources/llvm-project/llvm/utils/lit/tests/print-relative-path.py`
Tests `--relative-paths` / `-r` printer behavior. It shows that ordinary PASS/FAIL lines remain suite-relative, while summary lists switch from `suite :: file` names to repository-relative `Inputs/...` paths when requested. Integration role is output formatting.

## `sources/llvm-project/llvm/utils/lit/tests/progress-bar.py`
Checks the simple progress-bar output under `-s` with multiple failing tests. It validates interleaving of “Testing:” lines with individual FAIL records and the final 0..90 progress ruler. Purpose is console UI behavior.

## `sources/llvm-project/llvm/utils/lit/tests/reorder.py`
Regression for smart ordering from `.lit_test_times.txt`. It copies a timing file into place, runs lit, checks the rewritten timing file ordering, and verifies that the slow/failing test runs first while new/unrecorded tests appear later. Integration role is timing-cache consumption and update behavior.

## `sources/llvm-project/llvm/utils/lit/tests/selecting.py`
Broad selection/filtering test. It covers nonexistent inputs, `--allow-empty-runs`, regex `--filter` and `--filter-out` including env var forms, `--max-tests`, sharding math and diagnostics, large shard counts, and argument validation for shard bounds. Integration role is test selection semantics across many CLI inputs.

## `sources/llvm-project/llvm/utils/lit/tests/shell-parsing.py`
One-line driver that runs `python -m lit.ShUtil`. Purpose is delegating parser/lexer self-tests to the module entry point. No local logic.

## `sources/llvm-project/llvm/utils/lit/tests/show-result-codes.py`
CLI-level test for `--show-unsupported`, `--show-pass`, `--show-xfail`, etc. It ensures failing tests are always shown and that optional result sections appear only when requested. Integration role is summary printer filtering.

## `sources/llvm-project/llvm/utils/lit/tests/show-used-features.py`
Checks `--show-used-features` output for required/unsupported/xfail feature sets, including literal `{{[...]}}`-style features that must survive pattern-like syntax. Purpose is feature-usage reporting. No runtime logic beyond CLI invocation.

## `sources/llvm-project/llvm/utils/lit/tests/shtest-cat.py`
Integration test for lit’s internal `cat` builtin. It checks unsupported options, missing-file diagnostics, one successful case, and final summary counts. Purpose is builtin command correctness and failure rendering.

## `sources/llvm-project/llvm/utils/lit/tests/shtest-define.py`
Large end-to-end test suite for `DEFINE:` and `REDEFINE:` integrated-test directives. It bootstraps helper substitutions to run many fixture files, records available tests, covers syntax errors, redefinition/ambiguity protection, recursive substitution limits, local-vs-global substitution isolation, whitespace/escaping, and finally diffs expected vs actually run tests. Integration role is the full DEFINE/REDEFINE feature contract. Risk/study note: the file intentionally uses DEFINE/REDEFINE to test DEFINE/REDEFINE, so substitution ordering is critical.

## `sources/llvm-project/llvm/utils/lit/tests/shtest-encoding.py`
Minimal test file with `RUN: true` and a literal undecodable-looking character in a comment/body. Purpose is to ensure lit can read test files with awkward encodings or replacement characters without breaking parsing. No executable logic.

## `sources/llvm-project/llvm/utils/lit/tests/shtest-env-negative.py`
High-level regression for invalid `env` builtin usages, such as wrapping internal builtins like `cd`, `:`, `echo`, `export`, `mkdir`, `rm`, and `not rm`. It checks exact executed-command formatting and failure diagnostics. Integration role is command classification inside `env`.

## `sources/llvm-project/llvm/utils/lit/tests/shtest-env-path.py`
Verifies that `env` can set `PATH` so a shell script is found and run. It is restricted to Linux/Darwin because the fixture uses `/bin/sh`. Purpose is PATH propagation in the builtin `env` command.

## `sources/llvm-project/llvm/utils/lit/tests/shtest-env-positive.py`
Positive counterpart to the negative env suite. It checks no-subcommand `env`, `env -i`, `env -u`, nested `env`, environment visibility in subprocesses, and mixed assignment/unset forms. Integration role is correct environment layering and command display.

## `sources/llvm-project/llvm/utils/lit/tests/shtest-export.py`
Regression for the `export` builtin’s argument validation. It expects a failure when more than one assignment is given. Purpose is builtin parser/executor error handling.

## `sources/llvm-project/llvm/utils/lit/tests/shtest-external-shell-kill.py`
Detailed external-shell job-control regression. It validates that `cmd & PID=$!` only backgrounds the real command, not lit’s injected debug/tracing commands, by checking both stdout sequence and stderr `set -x`-style trace lines. Integration role is correctness and safety of debug instrumentation around background jobs.

## `sources/llvm-project/llvm/utils/lit/tests/shtest-format-argv0.py`
High-level regression ensuring external commands see argv[0] exactly as written, which matters for tools like `[` on some platforms. It runs the dedicated fixture suite and checks for PASS. Platform gating is documented in comments.

## `sources/llvm-project/llvm/utils/lit/tests/shtest-format.py`
Main integration test for `ShTest`. It covers internal and external shell failures, output/stderr capture, bad encoding/control chars, missing `RUN:` lines, REQUIRES/UNSUPPORTED/XFAIL expression handling, directory-local unsupported config, XPASS behavior, and XUnit XML serialization. This is the central behavioral contract for lit’s shell-based test format. Risk/study note: many assertions rely on exact human-readable formatting and XML escaping.

## `sources/llvm-project/llvm/utils/lit/tests/shtest-glob.py`
Regression for glob handling in internal shell commands. It expects an `UNRESOLVED` TypeError for `echo` receiving a `GlobItem` and a failing `mkdir` case with per-file errors. Purpose is exposing current limitations/bugs around glob expansion.

## `sources/llvm-project/llvm/utils/lit/tests/shtest-if-else.py`
Driver for conditional `RUN:` parsing tests. It runs one positive fixture and four negative fixtures, each checked against their own source files. Integration role is control-flow parsing in integrated test scripts.

## `sources/llvm-project/llvm/utils/lit/tests/shtest-inject.py`
Regression for `preamble_commands` injection. It checks both detailed trace formatting for an empty file and normal visible output ordering when file-local `RUN:` commands follow the injected commands. Purpose is preamble insertion semantics.

## `sources/llvm-project/llvm/utils/lit/tests/shtest-keyword-parse-errors.py`
High-level test for integrated-test keyword parse failures. It expects three tests to be `UNRESOLVED` for missing `RUN:`, duplicate `ALLOW_RETRIES`, and unterminated line continuation. Integration role is parser diagnostics.

## `sources/llvm-project/llvm/utils/lit/tests/shtest-not-posix.py`
POSIX-only regression for `not` handling of signal terminations. It expects one passing crash-inversion case and one failing normal-signal case. Purpose is distinguishing expected crash semantics from generic nonzero exits.

## `sources/llvm-project/llvm/utils/lit/tests/shtest-not.py`
Comprehensive integration test for `not` and `!`. It covers missing-subcommand errors, nesting, interactions with external commands and builtins, `--crash` restrictions, environment layering with `env`, exit-code handling, and summary totals. Integration role is the full negation-command contract in lit’s shell runner.

## `sources/llvm-project/llvm/utils/lit/tests/shtest-output-printing.py`
Regression for verbose failure output rendering, including multiple RUN lines, redirected output files, and truncation of large redirected output. Purpose is human-readable diagnostics for failed `ShTest` runs. Important study note: it checks that redirected-output snippets are inlined and truncated with explicit markers.

## `sources/llvm-project/llvm/utils/lit/tests/shtest-pushd-popd.py`
High-level test for `pushd`/`popd` argument validation and empty-stack behavior. It expects three failures and one pass. Integration role is directory-stack builtin correctness.

## `sources/llvm-project/llvm/utils/lit/tests/shtest-readfile-external.py`
External-shell regression for `%{readfile:...}` substitution, marked `ALLOW_RETRIES: 2` because of flakiness. It checks absolute/relative path substitution through `cat`, missing-file errors, and multiple substitutions on one line. Integration role is external-shell readfile expansion behavior.

## `sources/llvm-project/llvm/utils/lit/tests/shtest-readfile.py`
Internal-shell counterpart to the previous test, also marked `ALLOW_RETRIES: 2`. It validates that `%{readfile:...}` is expanded in executed commands, that missing files produce a clear error, and that environment propagation still works. Purpose is internal-shell readfile substitution behavior.

## `sources/llvm-project/llvm/utils/lit/tests/shtest-recursive-substitution.py`
High-level regression for `config.recursiveExpansionLimit`. It checks successful recursive expansion, limit-exceeded UNRESOLVED behavior, default non-recursive behavior, invalid config values, `None`, and percent-escaping semantics. Integration role is tying config fixtures to actual substitution results.

## `sources/llvm-project/llvm/utils/lit/tests/shtest-run-at-line.py`
Regression that `-a/-v/-vv` output makes failing RUN line numbers obvious. It compares external-shell stderr traces and internal-shell stdout traces across basic failures, empty RUN lines, continuations, and newline-injected substitutions. Integration role is diagnostic usability and location tracking.

## `sources/llvm-project/llvm/utils/lit/tests/shtest-shell-symlinks.py`
Simple integration test ensuring internal shell builtins behave correctly with symlinked directories, gated by `REQUIRES: symlinks`. It runs the dedicated suite and expects one PASS. Purpose is filesystem semantics around `rm`/path handling.

## `sources/llvm-project/llvm/utils/lit/tests/shtest-shell.py`
Large integration test for lit’s internal shell implementation. It exercises builtins like `:`, `diff`, `mkdir`, `rm`, `echo`, pipelines, redirects, parser errors, unified/context/recursive diff modes, encoding handling, globbing, pipefail, unicode paths, sequencing, and stderr/stdout capture, with extensive exact-output matching. Integration role is the core executable specification for `lit.ShUtil` + shell runner. Risk/study note: many known rough edges are documented directly in the expected output comments.

## `sources/llvm-project/llvm/utils/lit/tests/shtest-timeout.py`
Comprehensive per-test timeout regression for `ShTest`, gated on timeout support and excluding Windows. It covers external vs internal shell timeout behavior, config-driven timeout, quick success under long timeout, and CLI override of config timeout. Integration role is cancellation plumbing and timeout reporting across shell backends.

## `sources/llvm-project/llvm/utils/lit/tests/shtest-ulimit-nondarwin.py`
Platform-gated integration test for `ulimit` options not supported on Darwin. It checks `RLIMIT_AS`, `RLIMIT_STACK`, and toggling `RLIMIT_FSIZE` between numeric and `unlimited`. Purpose is non-Darwin resource-limit builtin semantics.

## `sources/llvm-project/llvm/utils/lit/tests/shtest-ulimit.py`
General `ulimit` regression excluding platforms without support. It snapshots the ambient `RLIMIT_NOFILE`, runs the fixture suite in lexical order, and checks argument validation, successful resource changes, and reset behavior. Integration role is builtin correctness plus state restoration.

## `sources/llvm-project/llvm/utils/lit/tests/shtest-umask.py`
Integration test for the `umask` builtin. It checks invalid literal parsing, too-many-arguments diagnostics, and summary counts, while marking Windows unsupported. Purpose is builtin validation and platform gating.

## `sources/llvm-project/llvm/utils/lit/tests/substitutions.py`
Tiny smoke test for built-in path substitutions like `%{s:basename}` and `%{t:stem}` / `%basename_t`. Purpose is proving core substitution helpers expand consistently. No other logic.

## `sources/llvm-project/llvm/utils/lit/tests/test-data-micro.py`
High-level test for formats that report both test metrics and micro-results. It runs the custom micro-data suite and checks printed metrics plus per-micro-test output blocks. Integration role is human-readable reporting for micro results.

## `sources/llvm-project/llvm/utils/lit/tests/test-data.py`
Regression for metric-reporting formats. It runs the INI-backed custom format and checks the result block includes integer, float, and string metrics. Purpose is text-output rendering for metrics.

## `sources/llvm-project/llvm/utils/lit/tests/test-output-micro-resultdb.py`
Checks ResultDB JSON output for micro-result-producing tests. It verifies base64-encoded artifacts, expected/pass status, summary HTML, and separate `testId` entries for the parent test and each micro-result. Integration role is ResultDB serialization of micro tests.

## `sources/llvm-project/llvm/utils/lit/tests/test-output-micro.py`
Checks lit’s generic JSON `--output` format for micro-results. It expects three micro-result entries with metrics and empty output plus one parent test entry with elapsed time, metrics, and output text. Purpose is machine-readable output schema coverage.

## `sources/llvm-project/llvm/utils/lit/tests/test-output-resultdb.py`
Validates ResultDB output for a normal metric test and a GoogleTest command-wrapper case. Important assertions are artifact contents, status/expected fields, and gtest-style `testId` naming down to `FirstTest/subTestA`. Integration role is ResultDB serialization across different test formats.

## `sources/llvm-project/llvm/utils/lit/tests/test-output.py`
Checks the generic JSON output schema for ordinary test metrics. It validates `code`, numeric `elapsed`, metric map contents, `name`, and `output`. Purpose is baseline machine-readable result serialization.

## `sources/llvm-project/llvm/utils/lit/tests/time-tests.py`
Tests timing-cache features. It first confirms `--skip-test-time-recording` suppresses `.lit_test_times.txt`, then checks `--time-tests` prints a histogram header and removes the generated timing file afterward. Integration role is timing-record/report control flow.

## `sources/llvm-project/llvm/utils/lit/tests/timeout-hang.py`
Regression for a former hang when timeout handling interacted with internal-shell exceptions. It runs a test that launches a nonexistent file under a long timeout, parses `Testing Time:` from lit output, and fails if the run exceeded a grace period well below the hard timeout. Integration role is ensuring immediate failure rather than cancellation-induced hang.

## `sources/llvm-project/llvm/utils/lit/tests/unique-output-file.py`
Tests `--use-unique-output-file-name` for result files. It shows that without the option an existing XUnit file is overwritten, while with the option the original is preserved and a new uniquely suffixed file is created. Integration role is safe output-file handling.

## `sources/llvm-project/llvm/utils/lit/tests/unit/ShUtil.py`
Python unit tests for `lit.ShUtil` lexer/parser classes. Important symbols are `ShLexer`, `ShParser`, `Command`, `Pipeline`, and `Seq`; the tests cover tokenization, quoting/escaping, redirection parsing, pipelines, and list operators. Integration role is low-level parser correctness independent of lit CLI. Study note: expected AST structures are compared directly, so representation stability matters.

## `sources/llvm-project/llvm/utils/lit/tests/unit/TestRunner.py`
Substantial unit test module for `lit.TestRunner`. It constructs a real `LitConfig`, discovers a custom-parser fixture suite, then tests `IntegratedTestKeywordParser` across TAG/LIST/SPACE_LIST/BOOLEAN_EXPR/INTEGER/COMMAND/CUSTOM/DEFINE/REDEFINE modes, duplicate/bad parser errors, and `applySubstitutions` including recursive expansion limits and invalid recursion values. Integration role is parser and substitution engine correctness below end-to-end CLI tests. Risk/study note: these tests assert exact error messages and `%dbg(...)` command rewriting.

## `sources/llvm-project/llvm/utils/lit/tests/unit/Util.py`
Unit tests for cached command execution via `LitConfig.run_command_cached` / `runCommandCached`. It covers basic execution, forwarding kwargs like `text=True`, lack of implicit `shell=True`, fatal-error handling, `allow_failure`, and cache reuse by comparing repeated `date` output across a sleep. Integration role is command-cache behavior and failure policy. Platform is explicitly non-Windows.

## `sources/llvm-project/llvm/utils/lit/tests/unittest-adaptor.py`
Script-level regression for `lit.LitTestCase.load_test_suite`. It loads a lit suite from a path provided on argv, runs it with `unittest.TextTestRunner`, and checks stderr formatting for one pass and one fail. Integration role is interoperability with Python’s `unittest` runner.

## `sources/llvm-project/llvm/utils/lit/tests/unparsed-requirements.py`
Small direct API test for `parseIntegratedTestScript`. It builds a `TestingConfig`, `TestSuite`, and `Test` object with prepopulated `requires`/`unsupported`/`xfails`, parses `Inputs/unparsed-requirements/test.py`, and exits nonzero if directive-derived values were not appended. Integration role is ensuring parser augments rather than replaces existing requirement lists.

## `sources/llvm-project/llvm/utils/lit/tests/unsupported-cl.py`
CLI/env regression for marking tests unsupported via `--unsupported`, `LIT_UNSUPPORTED`, and their negating forms `--unsupported-not` / `LIT_UNSUPPORTED_NOT`. It checks both unsupported and restored-pass behavior on a direct file path. Integration role is command-line policy overrides for test metadata.

## `sources/llvm-project/llvm/utils/lit/tests/usage.py`
Basic smoke test for `lit --help` and `lit --version`. It checks the usage prefix and version-number formatting. No deeper logic.

## `sources/llvm-project/llvm/utils/lit/tests/use-llvm-tool.py`
High-level integration test for `llvm_config.use_llvm_tool`. It documents ten lookup cases and checks exact note output showing env-path, build-dir, PATH, and explicit-search-path precedence, plus a fatal error when a required tool is missing. Integration role is end-to-end LLVM tool resolution behavior.
