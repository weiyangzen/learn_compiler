## `sources/llvm-project/llvm/utils/lit/lit/TestRunner.py`
Core shell-test engine: parses integrated test directives, expands substitutions, executes RUN pipelines via internal shell or external script, applies retries/update hooks, and emits `lit.Test.Result` logs. Key pieces are `TimeoutHelper`, `_executeShCmd`, `executeScriptInternal/executeScript`, directive classes (`CommandDirective`, `SubstDirective`), `IntegratedTestKeywordParser`, and `executeShTest`; it depends on `ShUtil`, `ShellEnvironment`, `InprocBuiltins`, `BooleanExpression`, and `lit.util`. Risks/study notes: very stateful flow, Windows/Unix divergence, recursive substitution corner cases, and updater/retry interactions are the main behavior hotspots.

## `sources/llvm-project/llvm/utils/lit/lit/TestTimes.py`
Persists per-test elapsed times in `.lit_test_times.txt` under exec root or source root fallback, and reloads them for smart ordering. `read_test_times()` tolerates malformed lines but can escalate through `lit_config.fatal`; `record_test_times()` writes negative times for failures so later heuristics can distinguish failed vs successful runs. Risk: format is ad hoc text and partial corruption affects scheduling.

## `sources/llvm-project/llvm/utils/lit/lit/TestingConfig.py`
Defines mutable suite/local configuration state and the default environment bootstrap. `fromdefaults()` seeds PATH, sanitizer/tool env passthrough, platform-specific variables, and initial features; `load_from_path()` executes arbitrary `lit.cfg` Python; `recursiveExpansionLimit` validates substitution recursion policy. Integration role: discovery loads these configs and TestRunner consumes fields like `environment`, `substitutions`, `pipefail`, `parallelism_group`, and retry settings. Risk: config scripts run with full Python `exec`, so behavior is intentionally dynamic and hard to statically reason about.

## `sources/llvm-project/llvm/utils/lit/lit/__init__.py`
Package metadata only: author/contact and version tuple/string. Integration role is packaging and report schema versioning through `lit.__version__` / `__versioninfo__`. No logic risk.

## `sources/llvm-project/llvm/utils/lit/lit/builtin_commands/__init__.py`
Empty package marker for Python-dispatched builtin commands. Its role is only import/package discovery.

## `sources/llvm-project/llvm/utils/lit/lit/builtin_commands/_launch_with_limit.py`
Wrapper executable for resource-limited subprocess launches. It scans `LIT_INTERNAL_ULIMIT_*` env vars, applies `resource.setrlimit` for a small supported set, then `subprocess.run()`s the real command and forwards the exit code. Risk: only works on platforms with `resource`, and only explicit limit names are honored.

## `sources/llvm-project/llvm/utils/lit/lit/builtin_commands/cat.py`
Python implementation of minimal `cat`, including `-v/--show-nonprinting` via `convertToCaretAndMNotation()`. Used by TestRunner as an out-of-process builtin for portability and to avoid external tool dependence. Risk/study note: text/binary mode handling diverges on Windows, and option support is intentionally narrow.

## `sources/llvm-project/llvm/utils/lit/lit/builtin_commands/diff.py`
Portable `diff` replacement supporting unified/context text diff, binary diff, recursive directory comparison, whitespace-ignore modes, `-I`, `-r`, and `--strip-trailing-cr`. Important symbols are `DiffFlags`, `compareTwoFiles/TextFiles/BinaryFiles`, `getDirTree`, and `compareDirTrees`; it depends on `difflib`, `locale`, and helper `util.abs_path_preserve_drive`. Risk: option coverage is partial vs system `diff`, and recursive/tree comparison behavior is custom.

## `sources/llvm-project/llvm/utils/lit/lit/cl_arguments.py`
CLI definition for `lit`, including test selection, execution, output/reporting, sharding, retries, coverage, and experimental flags. Important pieces are enums `TestOrder`/`TestOutputLevel`, argparse actions `TestOutputAction` and `AliasAction`, and validators like `_positive_int`; `parse_args()` also merges `LIT_OPTS`, with environment variables intentionally overriding CLI by append order. Risk: cross-option coupling is nontrivial, especially output-level aliasing and shard validation.

## `sources/llvm-project/llvm/utils/lit/lit/discovery.py`
Discovers suites, local configs, and tests by walking filesystem trees and loading `lit.cfg` / `lit.site.cfg` / `lit.local.cfg`. Important functions are `getTestSuite`, `getLocalConfig`, `getTestsInSuite`, and `find_tests_for_inputs`; it depends on `TestingConfig`, `Test`, and `util.abs_path_preserve_drive`. Study notes: supports config remapping via builtin `config_map`, nested suites, standalone tests, and config deep-copy inheritance. Risk: dynamic config execution plus mixed source/exec trees makes discovery subtle.

## `sources/llvm-project/llvm/utils/lit/lit/display.py`
Implements runtime progress and per-test result display. `create_display()` chooses a no-op display or progress-backed `Display`; `ProgressPredictor` estimates completion based on prior timings; `shouldPrintInfo()` gates result verbosity. Integration role: `main.run_tests()` wires `Display.update` as the progress callback. Risk: display logic depends on retry/flaky metadata and stdout encoding quirks.

## `sources/llvm-project/llvm/utils/lit/lit/formats/__init__.py`
Re-exports built-in test formats: `TestFormat`, `FileBasedTest`, `ExecutableTest`, `GoogleTest`, and `ShTest`. Integration role is ergonomic import surface for configs.

## `sources/llvm-project/llvm/utils/lit/lit/formats/base.py`
Defines the minimal format abstraction and two common file-based implementations. `FileBasedTest` filters files by suffix/excludes and yields `lit.Test.Test`; `ExecutableTest` simply runs the discovered path and treats nonzero exit as failure. Risk: intentionally small API, so advanced formats must override discovery/execution carefully.

## `sources/llvm-project/llvm/utils/lit/lit/formats/googletest.py`
GoogleTest adapter that discovers tests via `--gtest_list_tests`, optionally shards them, executes shards with JSON output, and can post-process shard JSON into per-test results. Key logic lives in `get_num_tests`, `getTestsInDirectory`, `execute`, `prepareCmd`, and `post_process_shard_results`; it depends on `lit.util.executeCommand`, `lit.Test`, `json`, and env vars like `GTEST_OUTPUT`. Risks: mutable `test.config.environment`, JSON-file lifecycle, shard naming/path parsing, and handling of crash/no-JSON cases.

## `sources/llvm-project/llvm/utils/lit/lit/formats/shtest.py`
Thin wrapper format for shell-script tests. It stores `execute_external`, extra substitutions, and preamble commands, then delegates execution to `lit.TestRunner.executeShTest()`. Integration role: primary LLVM regression-test format.

## `sources/llvm-project/llvm/utils/lit/lit/llvm/__init__.py`
LLVM-specific initialization shim. `initialize()` creates a global `llvm_config = config.LLVMConfig(...)` for use by LLVM lit configs.

## `sources/llvm-project/llvm/utils/lit/lit/llvm/config.py`
Large LLVM-centric config helper that enriches `TestingConfig` with platform features, tool substitutions, PATH/lib-path setup, Clang/LLD helpers, and environment scrubbing. Important APIs: `with_environment`, `use_default_substitutions`, `use_llvm_tool`, `clang_setup/use_clang`, `use_lld`, `add_tool_substitutions`, and feature probes like `clang_has_bounds_safety`; it depends on `lit.util`, `ToolSubst`, `FindTool`, and many config attributes set by CMake/site configs. Risks: strong coupling to host platform/toolchain layout and lots of string-based feature/substitution conventions.

## `sources/llvm-project/llvm/utils/lit/lit/llvm/subst.py`
Implements LLVM tool substitution resolution. `FindTool` resolves tools from params or PATH and adds a verifier flag to `llc` in one special case; `ToolSubst` builds regex-safe command substitutions with configurable unresolved behavior (`warn`, `fatal`, `break`, `ignore`). Integration role: consumed heavily by `LLVMConfig.add_tool_substitutions()`. Risk: regex extraction assumptions are strict and easy to misuse for nonstandard patterns.

## `sources/llvm-project/llvm/utils/lit/lit/main.py`
Top-level program flow: parse args, create `LitConfig`, discover tests, filter/order/shard them, run them, record times, post-process gtest shards, print summaries, and emit reports. Important helpers are `create_params`, `determine_order`, `filter_by_shard`, `mark_xfail`, `mark_unsupported`, `run_tests`, `execute_in_tmp_dir`, and `print_results`. Integration role: orchestrator across nearly all modules. Risk: many post-discovery mutations of test objects and environment state.

## `sources/llvm-project/llvm/utils/lit/lit/reports.py`
Implements report writers for JSON, XUnit XML, LuCI ResultDB JSON, and Chrome time-trace JSON. Important types are `Report`, `JsonReport`, `XunitReport`, `ResultDBReport`, and `TimeTraceReport`; helpers include `by_suite_and_test_path`, `remove_invalid_xml_chars`, and `gen_resultdb_test_entry`. Risk: skipped/unexecuted filtering differs by format, and XML escaping/control-char stripping is easy to regress.

## `sources/llvm-project/llvm/utils/lit/lit/run.py`
Parallel execution scheduler. `Run.execute()` sets a global deadline, spins one or more `multiprocessing.Pool`s (with a Windows worker-cap workaround), dispatches tests to `lit.worker.execute`, enforces max failures/global timeout, and marks untouched tests as skipped. Risks: pool splitting changes completion order assumptions, semaphore-based parallelism groups are external config contracts, and `_wait_for()` updates local tests in submission order rather than callback order.

## `sources/llvm-project/llvm/utils/lit/lit/util.py`
General utilities: bool parsing, path normalization, directory listing, tool lookup, histogram printing, subprocess execution with timeout, platform SDK helpers, process-tree killing, memoization, and cached `subprocess.run`. Important contracts are `executeCommand()`, `killProcessAndChildren()`, `abs_path_preserve_drive()`, and `pythonize_bool()`. Risk: heavy platform branching; timeout/kill behavior depends on `psutil` except on AIX/zOS.

## `sources/llvm-project/llvm/utils/lit/lit/worker.py`
Worker-side test execution entrypoints for multiprocessing. `initialize()` captures shared `lit_config` and semaphores; `execute()` applies any parallelism-group semaphore then calls `_execute`; `_execute_test_handle_errors()` converts exceptions to `UNRESOLVED` unless debug mode re-raises. Integration role: isolates per-test execution and stamps elapsed/start/pid. Risk: worker results are pickled back, so hidden side effects in configs/formats do not propagate.

## `sources/llvm-project/llvm/utils/lit/pyproject.toml`
Minimal PEP 517 build metadata using `setuptools.build_meta`. Integration role: modern packaging backend declaration.

## `sources/llvm-project/llvm/utils/lit/setup.py`
Legacy setuptools entrypoint for packaging/installing `lit`. It imports package metadata from `lit`, reads `README.rst`, discovers packages, and exposes console script `lit = lit.main:main`. Risk: mutates cwd/sys.path at import time to support out-of-tree invocation.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/allow-retries/does-not-succeed-within-limit.py`
Minimal integrated test exercising `ALLOW_RETRIES: 3` plus perpetual failure (`RUN: false`). Integration role: verifies retry exhaustion still reports failure.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/allow-retries/lit.cfg`
Test-suite config for allow-retries fixtures. Uses `ShTest`, `.py` suffixes, and injects `%python` / `%counter` substitutions from lit params. Study note: `test_source_root` and `test_exec_root` left `None` so defaults/discovery behavior are exercised.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/allow-retries/more-than-one-allow-retries-lines.py`
Negative test with duplicate `ALLOW_RETRIES` directives and a trivial `RUN: true`. It targets `_parseKeywords()` validation that only one retry directive is allowed.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/allow-retries/not-a-valid-integer.py`
Negative parser fixture: `ALLOW_RETRIES` gets a non-integer token. It exercises `ParserKind.INTEGER` validation and error reporting.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/allow-retries/succeeds-within-limit.py`
Stateful retry test: script uses a counter file and exits successfully only on the fourth invocation while the directive allows five retries. Integration role: validates `_runShTest()` retry loop and flaky/fixed result categorization.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/check_path.py`
Standalone helper script that prints `os.path.isdir`/`os.path.isfile` for given paths. It is a small utility fixture for substitution/path normalization tests.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/config-map-discovery/driver.py`
Harness for discovery remapping tests. It normalizes a main config path, builds builtin param `config_map`, rewrites `sys.argv`, and invokes `lit.main.main()` so discovery loads an alternate config instead of the original.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/config-map-discovery/lit.alt.cfg`
Alternate suite config used by the config-map test. It sets a normal `ShTest` suite rooted at a sibling `tests` directory and uses `abs_path_preserve_drive(__file__)` to define exec/source roots deterministically.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/config-map-discovery/main-config/lit.cfg`
Sentinel config that only prints `"ERROR: lit.cfg invoked!"`. Purpose: prove remapping prevented the original config from being executed.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/custom-result-category/format.py`
Defines custom `ResultCode`s and a `MyFormat` subclass of `ShTest` that rewrites pass/fail codes after execution. Integration role: tests report/display plumbing with nonstandard result categories.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/custom-result-category/lit.cfg`
Suite config for the custom result-category test. It imports local `format.py` via `site.addsitedir`, then installs `format.MyFormat()` as the test format. Risk/study note: visible code references `os.path.dirname(__file__)` without importing `os`, so the fixture relies on broader context or is intentionally broken for a test.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/diff-test-update-retry/1.in`
Simple expected-content source file containing `FOO`. Used as the copied output target in diff-update-retry fixtures.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/diff-test-update-retry/lit.cfg`
Suite config for diff-update-retry inputs. Uses `ShTest` on `.test` files with default roots.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/diff-test-update-retry/multiple-split-file-enough-retries.in`
Integrated test with `ALLOW_RETRIES: 5`, `split-file`, copied `out.txt`, and four `diff --strip-trailing-cr` checks against split expected fragments. It exercises test-updater plus retry flow where enough retries exist to update successive expected chunks.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/diff-test-update-retry/multiple-split-file-not-enough-retries.in`
Same structure as above but with `ALLOW_RETRIES: 2`. Purpose: confirm updater-driven retries stop before all failing split outputs can be repaired.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/diff-test-update-retry/multiple-split-file-unrelated-failure.in`
Variant with retries and multiple diff targets plus a final `not echo ...` failure unrelated to updateable expected files. It checks that updater/retry logic does not mask or “fix” non-diff failures.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/diff-test-update-retry/single-split-file.in`
Single expected-fragment retry case with `ALLOW_RETRIES: 1`. It is the smallest reproducer for “update once, rerun once” behavior.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/diff-test-update/1.in`
Fixture input content `FOO`; copied into outputs for diff-update tests.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/diff-test-update/2.in`
Fixture input content `BAR`; likely used to validate populated expected-file updates distinct from `1.in`.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/diff-test-update/lit.cfg`
Suite config for diff-update inputs. Standard `.test` `ShTest` suite.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/diff-test-update/multiple-split-file-populated.in`
Split-file diff-update case where `test3.expected` already contains mismatching content (`BAR\n\nBAZ`). It checks updater replacement/merge behavior for populated split fragments.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/diff-test-update/multiple-split-file.in`
Same split-file structure but empty `test3.expected`. Purpose: baseline update of one fragment among unrelated split sections.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/diff-test-update/single-split-file-no-expected.in`
Single-file diff where the compared file is `%t/test.txt` rather than a `.expected` name. Study note: likely checks updater support or refusal for non-expected filenames.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/diff-test-update/single-split-file-populated.in`
Single expected file initially containing `BAR`; copied output is `FOO`. It validates overwriting a populated expected file.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/diff-test-update/single-split-file.in`
Single expected file initially empty. It is the minimal diff-update happy path.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/diff-test-update/split-both.in`
Fixture where both compared files come from `split-file` sections and both are intentionally wrong (`expected` says `FOO`, output says `BAR`, runtime output says `baz`). It exercises ambiguity when both diff operands are managed split fragments.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/diff-test-update/split-c-comments.in`
C/C++-comment style integrated test directives using `// RUN:` and `//---`. Purpose: ensure parser/update logic is not tied to `#` comments only.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/diff-test-update/split-whitespace.in`
Same scenario as above but with quoted substitutions and whitespace around paths. It targets parser robustness for quoted path operands.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/discovery-getTestsForPath/custom_format.py`
Custom format overriding `getTestsForPath()` to synthesize two generated test files (`one.test`, `two.test`) under the exec path and yield them as `lit.Test.Test` instances. Integration role: verifies discovery honors custom per-path expansion instead of plain file mapping. Risk: the method writes files during discovery.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/discovery-getTestsForPath/lit.cfg`
Config for the custom discovery-format test. It imports `CustomFormat`, sets `.test` suffixes, and leaves roots defaulted.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/discovery/lit.cfg`
Top-level discovery fixture config. It defines a `ShTest` `.txt` suite, leaves roots unset to test defaulting/exec-root variants, and seeds `an_extra_variable`, ordered `available_features`, and ordered `substitutions` for `--show-suites`/inheritance tests.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/discovery/subdir/lit.local.cfg`
Local config overriding suffixes to `.py` and asserting inheritance of `an_extra_variable` from the parent suite config. Purpose: validate deep-copy config inheritance and local override loading.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/discovery/subdir/test-three.py`
Tiny `RUN: true` shell test discovered only because the local config switched suffixes to `.py`. Integration role: confirms local-config suffix override works.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/discovery/subsuite/lit.cfg`
Nested suite config named `sub-suite` with its own `.txt` `ShTest` format and default roots. Purpose: verify nested-suite discovery boundaries.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/escape-color/lit.cfg`
Basic `.txt` `ShTest` suite for color-escaping related tests. Visible file only provides the config shell.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/exec-discovery-in-tree/lit.cfg`
Suite config that asserts site config has already set `test_source_root` and `test_exec_root`, then installs a `.txt` `ShTest` suite. Integration role: validates in-tree exec-root discovery via `lit.site.cfg`.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/exec-discovery-in-tree/obj/lit.site.cfg`
Site config for the in-tree exec-discovery fixture. It sets exec/source roots relative to itself and delegates to the source `lit.cfg` via `lit_config.load_config(...)`.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/exec-discovery/lit.site.cfg`
Site config that reuses the separate `discovery` source suite but sets a distinct exec root. Purpose: verify source/exec root split handling in discovery.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/fake-externals/fake_external.py`
Failure helper that prints an error if an external command was invoked unexpectedly. Used to ensure internal/builtin command paths are taken instead of shelling out.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/filter-failed/lit.cfg`
Minimal `.txt` `ShTest` suite for testing `--filter-failed` behavior. Only configuration is visible here.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-cmd-wrapper/lit.cfg`
Configures a `GoogleTest` suite whose test command is wrapped by `sys.executable`; on Windows/cygwin it adjusts the suffix expectation. Purpose: verify `GoogleTest.prepareCmd()` and `run_under` handling.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-crash/DummySubDir/OneTest.py`
Fake gtest executable: lists tests on `--gtest_list_tests`, requires sharding/json env vars at run time, emits partial stdout/stderr, crashes for shard 0, and writes empty JSON only for other shards. It exercises crash reporting when a shard fails before producing usable JSON.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-crash/lit.cfg`
Minimal `GoogleTest("DummySubDir", "Test")` suite for the shard-crash scenario.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-detect-duplicate/DummySubDir/OneTest.py`
Fake gtest that emits one discovered test and writes real JSON for shard 0 but dummy empty JSON for other shards. Integration role: validates shard post-processing and duplicate-test detection logic.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-detect-duplicate/lit.cfg`
Minimal GoogleTest suite binding for the duplicate-detection fixture.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-discovery-failed/lit.cfg`
Configures a GoogleTest suite over `subdir`. It is paired with a non-gtest executable to test graceful discovery failure reporting.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-discovery-failed/subdir/OneTest.py`
Intentional non-gtest program that exits immediately with `SystemExit("We are not a valid gtest executable!")`. Purpose: ensure discovery warnings generate a synthetic failing test instead of silent omission.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-format-respect-gtest-sharding-env-vars/DummySubDir/OneTest.py`
Comprehensive fake gtest: lists tests, requires sharding/output env vars, writes structured JSON with pass/fail/skipped/unresolved cases, and when unsharded emits stdout/stderr plus nonzero exit for one failing test. It exercises `GoogleTest.execute()` handling of env overrides, failure extraction, skipped tests, unresolved results, and random seed propagation.

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-format-respect-gtest-sharding-env-vars/lit.cfg`
GoogleTest suite config for the sharding-env-var behavior test. It wires the fake executable directory into the standard gtest format.
