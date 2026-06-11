## `sources/babeltrace/tests/bitfield/test-bitfield.cpp`
- Purpose: exhaustive Catch2 coverage for `bt_bitfield_write()`/`bt_bitfield_read()` across signed/unsigned values, varying start bit, field length, and backing storage unit (`char` through `long long`).
- Key symbols/config: `fct()` exists only to inspect generated write code in `objdump`; `TEST_LEN=128`; `fls_u32()`/`fls_u64()` compute minimum bit width; `check_result_impl()` emits detailed buffer dumps on mismatch; `run_test_*` functions split write/read and signed/unsigned cases.
- Dependencies/integration/risks: depends on `compat/bitfield.h` and Catch2; stresses sign-extension and cross-unit layout semantics rather than external I/O. Random tests use `srand(time(NULL)+i)`, so coverage varies by run; loops are very large, so failures are localized well but runtime is intentionally brute-force.

## `sources/babeltrace/tests/cli/bt_plugin_list_plugins.py`
- Purpose: minimal Python plugin used by CLI `list-plugins` tests to expose one source, one filter, and one sink with plugin metadata.
- Key symbols/config: `ThisIsASource`, `ThisIsAFilter`, `ThisIsASink`; decorators `@bt2.plugin_component_class`; `bt2.register_plugin(..., version=(1, 2, 3, "bob"), description=..., author=..., license=...)`.
- Dependencies/integration/risks: depends only on `bt2`; integration target is plugin discovery and output formatting. Component bodies are intentionally inert, so failures here would indicate plugin registration or CLI rendering issues, not graph execution logic.

## `sources/babeltrace/tests/cli/bt_plugin_params.py`
- Purpose: test plugin for CLI parameter parsing and delivery into a sink component.
- Key symbols/config: `SinkThatPrintsParams.__init__()` adds input port `"in"` and prints `to_string(params)` immediately; `_user_consume()` raises `bt2.Stop` to terminate cleanly; plugin name is `"params"`.
- Dependencies/integration/risks: depends on `bt2` and local helper `cli_params_to_string.to_string`; integration point is `--params` syntax handling. Printing from constructor means tests observe initialization-time parameter state, not per-message behavior.

## `sources/babeltrace/tests/cli/bt_plugin_query.py`
- Purpose: plugin backing `babeltrace2 query` tests, especially parameter ordering and query failure propagation.
- Key symbols/config: `SourceWithQueryThatPrintsParams._user_query()` returns `f"{obj}:{to_string(params)}"` unless `obj == "please-fail"`, in which case it raises `ValueError("catastrophic failure")`; plugin name is `"query"`.
- Dependencies/integration/risks: depends on `bt2` and `cli_params_to_string`; no streaming behavior is exercised. Useful for studying how Python query exceptions are surfaced by the CLI.

## `sources/babeltrace/tests/cli/bt_plugin_test_cli_exit_status.py`
- Purpose: plugin that deterministically drives CLI exit-status paths for stop, interrupt, and generic error cases.
- Key symbols/config: `StatusIter.__next__()` interprets `case` from output-port user data: `"STOP"` raises `bt2.Stop`, `"INTERRUPTED"` sends `SIGINT` to self and waits for `_is_interrupted`, `"ERROR"` raises `TypeError`; `StatusSrc` forwards `params["case"]`.
- Dependencies/integration/risks: depends on `os`, `time`, `signal`, `bt2`; integration target is CLI process-level return code logic. The interrupt path is timing-sensitive and polls for up to 10 seconds, so failures can reflect graph interrupt propagation latency.

## `sources/babeltrace/tests/cli/test_auto_src_comp_discovery_grouping.py`
- Purpose: pytest for automatic source-component discovery grouping behavior in the CLI `convert` command.
- Key symbols/config: calls `btu_cli.run_cli_sink_text_details_test()` with inputs `"ABCDE"`, a trace directory, and a non-matching string; compares stdout to `convert-auto-src-comp-discovery-grouping.expect`.
- Dependencies/integration/risks: depends on `bt_tests_utils` and `bt_tests_cli_utils`; plugin path is `common-data/auto-src-comp-discovery/grouping`. Also asserts a specific warning on `stderr`, so it validates both grouping results and unmatched-input diagnostics.

## `sources/babeltrace/tests/cli/test_auto_src_comp_discovery_log_level.py`
- Purpose: validates how `--log-level` is assigned to auto-discovered source components when one input expands to one or multiple sources.
- Key symbols/config: fixture `plugin_dir`; helper `_run_log_level_test()`; four parametrically different scenarios asserting rendered stream names like `TestSourceA: LoggingLevel.DEBUG`.
- Dependencies/integration/risks: depends on `bt_tests_cli_utils` and the test plugin under `common-data/auto-src-comp-discovery/params-log-level`. These tests encode precedence/override rules for overlapping discovery groups; regressions will appear as changed component naming in sink output.

## `sources/babeltrace/tests/cli/test_auto_src_comp_discovery_params.py`
- Purpose: companion to the log-level tests, but for component parameters applied to discovered source components.
- Key symbols/config: `_run_params_test()` and four scenarios using `btu_cli.CliParams(...)`; expected stream names reflect merged `test-*` parameters.
- Dependencies/integration/risks: same plugin dependency as the log-level file. Important study point is parameter merge precedence when a component is selected by both a single-input group and a broader multi-input group.

## `sources/babeltrace/tests/cli/test_convert_args.py`
- Purpose: large golden test matrix for the legacy `convert` command’s `--run-args` expansion and failure diagnostics.
- Key symbols/config: `test_convert_run_args_success()` compares exact generated run arguments; `test_convert_run_args_failure()` checks non-zero exit, empty stdout, and expected `stderr` substrings. Cases cover implicit source/sink insertion, name collision renaming, trimmer/debug-info insertion, legacy `-i/-o`, field/name projection, clock options, and option-conflict errors.
- Dependencies/integration/risks: depends on `shlex`, `pytest`, and `bt_tests_cli_utils`; this file is effectively a spec for CLI argument normalization. Risks are brittle string expectations and dense behavioral coupling: small CLI wording or ordering changes can break many cases.

## `sources/babeltrace/tests/cli/test_exit_status.py`
- Purpose: end-to-end assertions for CLI exit codes using the dedicated test plugin.
- Key symbols/config: `_run_exit_status_test()` runs `-c src.test-exit-status.StatusSrc` with a `case` parameter; three test classes validate interrupt=`2`, error=`1`, stop=`0`, plus stdout/stderr expectations.
- Dependencies/integration/risks: integrates directly with `bt_plugin_test_cli_exit_status.py`; scoped fixtures avoid rerunning each scenario per assertion. Good reference for the CLI’s public exit-status contract.

## `sources/babeltrace/tests/cli/test_help.py`
- Purpose: verifies `babeltrace2 help` success and failure behavior for plugins and component classes.
- Key symbols/config: separate test classes cover known plugin (`ctf`), known component (`src.ctf.fs`), missing argument, extra arguments, unknown plugin, unknown component under known plugin, and unknown plugin in component descriptor.
- Dependencies/integration/risks: depends on `bt_tests_cli_utils`; assertions check both exit status and whether stdout falls back to plugin help on partial lookup failure. String matching is exact enough to encode current UX wording.

## `sources/babeltrace/tests/cli/test_intersection.py`
- Purpose: checks `--stream-intersection` behavior against known trace fixtures.
- Key symbols/config: `_count_lines()` counts emitted events; `_run_cli()` optionally prepends `--stream-intersection`; parametrized cases define total event count, intersected count, or expected error.
- Dependencies/integration/risks: depends on `bt_tests_cli_utils` and CTF fixture layout. Uses line count as proxy for event count, so it assumes stable pretty-printer output shape.

## `sources/babeltrace/tests/cli/test_list_plugins.py`
- Purpose: validates `list-plugins` output formatting for the Python plugin defined next to it.
- Key symbols/config: module-scoped `cli_run`; `_extract_plugin_section()` finds a named block in stdout; `test_plugin_entry_content()` compares exact multi-line text including path, version `1.2.3bob`, metadata, and component class names.
- Dependencies/integration/risks: depends on regex, `textwrap`, `bt_tests_utils`, and `bt_tests_cli_utils`. Very formatting-sensitive: path rendering, section ordering, and component labeling are part of the tested contract.

## `sources/babeltrace/tests/cli/test_output_ctf_metadata.py`
- Purpose: tests `-o ctf-metadata` for valid-trace success, exact metadata output, and invalid input failure.
- Key symbols/config: success case runs CLI with a known trace; output case compares stdout to `test-output-ctf-metadata.expect`; failure case intentionally passes the whole traces root.
- Dependencies/integration/risks: depends on `bt_tests_utils` and `bt_tests_cli_utils`. This is a direct golden test for metadata-only emission, so any metadata normalization change will surface here.

## `sources/babeltrace/tests/cli/test_output_path_ctf_non_lttng_trace.py`
- Purpose: verifies that `sink.ctf.fs` preserves relative directory structure when copying generic CTF traces from nested input directories.
- Key symbols/config: fixture `output_dir` builds nested input trees with `shutil.copytree`, runs CLI with `-c sink.ctf.fs` and `path=...`, then tests for `metadata` files at mirrored relative paths.
- Dependencies/integration/risks: depends on `pathlib`, `shutil`, pytest, and CLI utils. It checks filesystem layout only, not event content; useful for path-mapping semantics of non-LTTng inputs.

## `sources/babeltrace/tests/cli/test_packet_seq_num.py`
- Purpose: tests warnings about lost packets inferred from packet sequence numbers.
- Key symbols/config: `test_no_lost()` asserts warning absence; `test_lost()` extracts counts from `stderr` with regex `WARNING: Tracer discarded (\d+) packet`.
- Dependencies/integration/risks: depends on regex and CLI utils. This encodes warning text and count aggregation order; a wording change or different warning grouping would break tests even if semantics remain correct.

## `sources/babeltrace/tests/cli/test_params.py`
- Purpose: end-to-end validation of CLI parameter-string parsing across scalar, collection, and nested map syntaxes.
- Key symbols/config: parametrized cases cover nulls, booleans, signed/unsigned integers with different bases, strings with escapes, floats, scientific notation, arrays, and maps; runs `sink.params.SinkThatPrintsParams`.
- Dependencies/integration/risks: depends on local params plugin and CLI utils. Because output is normalized via helper formatting, this file is a compact spec for parameter parser semantics and merge behavior.

## `sources/babeltrace/tests/cli/test_query.py`
- Purpose: exercises `babeltrace2 query` success paths, parameter merge ordering, and several failure modes.
- Key symbols/config: module fixture `plugin_dir`; success cases show ordered `-p` overriding; failure cases cover query-method exception, missing component class, and malformed parameter syntax.
- Dependencies/integration/risks: depends on the local query plugin plus CLI utils. It asserts that failures produce empty stdout, non-zero exit, generic `ERROR:` framing, and a specific diagnostic substring.

## `sources/babeltrace/tests/cli/test_trace_copy.py`
- Purpose: validates that copying success traces through `sink.ctf.fs` yields readable traces with output equivalent to the originals.
- Key symbols/config: `_succeed_traces()` enumerates CTF v1 and v2 fixtures; `pytest_generate_tests()` expands cases dynamically; `_has_duplicate_timestamps()` decides whether text output must be sorted before comparison.
- Dependencies/integration/risks: depends on pytest and CLI utils. Comparison is based on pretty text output with `--no-delta`, so it verifies readback equivalence rather than binary identity; duplicate timestamps are a known normalization hazard handled explicitly.

## `sources/babeltrace/tests/cli/test_trace_read.py`
- Purpose: broad smoke test that all known “succeed” traces are readable and all known “fail” traces are rejected.
- Key symbols/config: `pytest_generate_tests()` dynamically parametrizes `succeed_trace` and `fail_trace` from `common-data/ctf-traces/1`; tests check success with `check=True` or non-zero return code.
- Dependencies/integration/risks: depends on CLI utils and fixture directory structure. Coverage is limited to CTF version 1 in this file.

## `sources/babeltrace/tests/cli/test_trimmer.py`
- Purpose: verifies time-range trimming behavior for many timestamp formats, timezones, and invalid input strings.
- Key symbols/config: `_count_output_lines()`; success matrices for GMT and EST (`extra_env={"TZ": "EST5"}`) cover relative times, absolute times, partial precision, and seconds-from-origin; failure matrix checks malformed dates/timestamps and requires `Invalid date/time format` on `stderr`.
- Dependencies/integration/risks: depends on CLI utils and the `wk-heartbeat-u` trace. This is a strong behavioral spec for parser/timezone handling; line-count assertions assume one output line per event.

## `sources/babeltrace/tests/common-data/auto-src-comp-discovery/grouping/bt_plugin_test.py`
- Purpose: test plugin defining multiple source component classes with distinct auto-discovery support/grouping rules.
- Key symbols/config: `TestIter` emits only stream-beginning/end messages with stream names derived from component class and sorted basename inputs; `Base` creates a trace/stream class and stores `inputs`; `TestSourceExt`, `TestSourceSomeDir`, `TestSourceABCDE` implement `_user_query("babeltrace.support-info", ...)` with weights/groups; `TestSourceNoQuery` intentionally has no query method.
- Dependencies/integration/risks: depends on `os` and `bt2`; integration target is CLI auto source discovery. Important study point: support-info can return `0`, `1`, `1.0`, or dicts with `weight`/`group`, and the directory source explicitly prevents recursion into `"some-dir"`.

## `sources/babeltrace/tests/common-data/auto-src-comp-discovery/params-log-level/bt_plugin_test.py`
- Purpose: test plugin for verifying parameter propagation, logging-level propagation, and Python object passing into discovered source components.
- Key symbols/config: `TestIter` names streams based on `params["what"]`: either sorted `test-*` items, `self._component.logging_level`, or raw `obj`; `Base` stores `params`, `obj`, and a stream class in output-port user data; `TestSourceA` and `TestSourceB` match `aaa*` and `bbb*` files via support-info with grouping.
- Dependencies/integration/risks: depends on `os` and `bt2`; used by both params and log-level CLI tests. Assertions inside `TestIter` make this plugin intentionally strict about expected object types and `what` modes.

## `sources/babeltrace/tests/conftest.py`
- Purpose: central pytest configuration for Babeltrace tests, including environment/bootstrap logic, reusable fixtures, plugin availability gating, and dynamic Catch2 test collection.
- Key symbols/config: `_set_config_build_root_tests_dirs()` derives build paths from `BT_TESTS_BUILDDIR`; session/configure hooks attach `build_root_dir`, `build_tests_dir`, `ctf_traces_dir`; many session fixtures expose discovered bt2 component classes. `_Catch2TestFile` maps `test-*.cpp` sources to built test binaries, lists Catch2 tests with `--list-tests`, and creates `_Catch2TestItem`s that run a single test case.
- Dependencies/integration/risks: depends on `pytest`, `bt2`, `bt_tests_utils`, and environment setup from `tests/utils/env.sh`. This file is the bridge between Python pytest and compiled Catch2 binaries; failures here can suppress large swaths of the suite.

## `sources/babeltrace/tests/cpp-common/test-c-string-view.cpp`
- Purpose: Catch2 coverage for comparison operators and `startsWith()` on `bt2c::CStringView`.
- Key symbols/config: `CStringViewFixture` provides equal-content/different-storage strings; tests cover `CStringView` equality/inequality against another view, `const char *`, and `std::string`, plus several prefix edge cases.
- Dependencies/integration/risks: depends on `cpp-common/bt2c/c-string-view.hpp` and Catch2. The focus is API semantics around content equality rather than pointer identity.

## `sources/babeltrace/tests/cpp-common/test-unicode-conv.cpp`
- Purpose: verifies UTF-16/UTF-32 big-/little-endian to UTF-8 conversion and error reporting in `bt2c::UnicodeConv`.
- Key symbols/config: fixture creates `bt2c::UnicodeConv` with a no-op logger; `requireUtf8Eq()` compares raw UTF-8 bytes including terminator; success tests feed fixed encoded byte arrays; `requireThrowsWithInvalidData()` validates thrown `bt2::Error` and current-thread error-cause text from C API.
- Dependencies/integration/risks: depends on `unicode-conv.hpp`, C error APIs, and Catch2. Error tests are precise about `g_iconv()` message text and byte offsets, so implementation or libc-message changes could be visible.

## `sources/babeltrace/tests/cpp-common/test-uuid.cpp`
- Purpose: comprehensive API/semantic tests for `bt2c::Uuid` and `bt2c::UuidView`.
- Key symbols/config: fixture builds a known UUID and view; tests cover formatting via `fmt::to_string`, `str()`, indexing, size, equality/ordering, `generate()`, iterators, `data()`, validation of UUID strings, conversions between owning/view types, construction/assignment from raw bytes, nil detection, and copy operations.
- Dependencies/integration/risks: depends on `fmt`, `uuid.hpp`, and Catch2. This is effectively the behavioral contract for the UUID wrapper types, including formatting integration.

## `sources/babeltrace/tests/ctf-writer/test-ctf-writer.cpp`
- Purpose: very large Catch2 integration test for the legacy CTF writer C API, covering field types, clocks, event classes, streams, metadata, packet context/header customization, packet resizing, and trace emission.
- Key symbols/config: helper functions `append_simple_event()`, `append_complex_event()`, `packet_resize_test()`, `test_empty_stream()`, `test_custom_event_header_stream()`, `test_instantiate_event_before_stream()`, `append_existing_event_class()`; global `current_time` and `packet_resize_test_length`; `TEST_CASE("CTF writer: full")` builds a writer, configures environment fields and clock properties, writes events, flushes metadata, and optionally uses `TEST_CTF_WRITER_TRACE_DIR` / `PACKET_RESIZE_TEST_LENGTH`.
- Dependencies/integration/risks: depends on the deprecated `babeltrace2-ctf-writer/*` API, `glib`, POSIX headers, `common.h`, and Catch2. This file is ABI-heavy and reference-count-heavy; study ownership patterns (`bt_ctf_object_put_ref`) and “frozen after instantiation” assertions. It doubles as a regression harness for emitted trace layout and writer state-machine rules.

## `sources/babeltrace/tests/ctf-writer/test_ctf_writer_trace.py`
- Purpose: Python wrapper that executes the compiled `test-ctf-writer` binary and validates produced trace event count.
- Key symbols/config: creates a temp trace directory, runs binary test case `CTF writer: full` with `TEST_CTF_WRITER_TRACE_DIR`, then asserts `len(btu.tcmi_events(str(trace_dir))) == 100003`.
- Dependencies/integration/risks: depends on `bt_tests_utils`; integrates the C++ writer test with Python-side trace inspection. The expected count implicitly depends on the C++ test’s packet resize length default and written event inventory.

## `sources/babeltrace/tests/lib/conds/clk-cls-compat-postconds-triggers.cpp`
- Purpose: generates condition-trigger cases that intentionally violate clock-class compatibility postconditions.
- Key symbols/config: `ClockClsCompatRunIn` is a `RunIn` subclass producing two messages from combinations of `StreamBeg` and `MsgIterInactivity`; `CreateClockCls` closures build clock classes with different origin/identity properties; `addClkClsCompatTriggers()` enumerates all valid message-type combinations and attaches condition IDs per MIP version.
- Dependencies/integration/risks: depends on `RunIn`, `bt2` C++ wrappers, `fmt`, shared UUID constants, and helper `forEachMipVersion()`. Key study point is API drift across MIP 0 vs 1+: MIP 0 uses `uuid`, while later MIPs use `(namespace, name, uid)` identity semantics.

## `sources/babeltrace/tests/lib/conds/clk-cls-compat-postconds-triggers.hpp`
- Purpose: declaration header for clock-class compatibility trigger registration.
- Key symbols/config: single function `addClkClsCompatTriggers(CondTriggers& triggers);`.
- Dependencies/integration/risks: depends on `utils.hpp` for `CondTriggers`; purely organizational.

## `sources/babeltrace/tests/lib/conds/conds-triggers.cpp`
- Purpose: main program assembling all condition triggers used by the condition-abort test harness.
- Key symbols/config: `makeSimpleTrigger()` helper; `createUIntFc()` helper; `main()` populates `CondTriggers` with graph MIP version validation, integer field-value-range preconditions, clock-class compatibility postconditions, and field-class/trace-class preconditions, then calls `condMain(...)`.
- Dependencies/integration/risks: depends on Babeltrace C/C++ APIs plus the trigger-registration units. This is the executable entry point that `tests/lib/conds/conftest.py` introspects with `list` and exercises with `run`.

## `sources/babeltrace/tests/lib/conds/conftest.py`
- Purpose: custom pytest collector/executor for condition-trigger binaries that are expected to abort.
- Key symbols/config: parses JSON from `conds-triggers.bin list` into `_CondTriggerDescriptor`s, distinguishing `pre` vs `post` by `cond-id` prefix; `_CondTriggerTestItem.runtest()` runs `conds-triggers run <name>`, enforces timeout, expects `SIGABRT` on POSIX, and checks `stderr` for `Condition ID: ...`; `pytest_collect_file()` activates only for `conds-triggers.cpp`.
- Dependencies/integration/risks: depends on `tjson`, `pytest`, `subprocess`, and `bt_tests_utils`. This harness is tightly coupled to the CLI contract of `conds-triggers.bin` and to libbabeltrace’s abort/reporting behavior.

## `sources/babeltrace/tests/lib/conds/fc-tc-match-preconds-triggers.cpp`
- Purpose: registers precondition triggers for field-class creation/composition APIs that require trace-class consistency.
- Key symbols/config: `addFcTcMatchTriggers()` emits cases for static/dynamic arrays, options, variants, and structure members, split by MIP 0-only, MIP 1+-only, and all-version cases. Each closure creates two trace classes and intentionally mixes field classes or field locations from the wrong one.
- Dependencies/integration/risks: depends on `bt2` C++ wrappers, integer range-set helpers, spans, and `fmt`. This file is effectively a matrix of API contracts around ownership/provenance of field classes across MIP generations.

## `sources/babeltrace/tests/lib/conds/fc-tc-match-preconds-triggers.hpp`
- Purpose: declaration header for field-class/trace-class mismatch trigger registration.
- Key symbols/config: `addFcTcMatchTriggers(CondTriggers& triggers);`.
- Dependencies/integration/risks: depends on `utils.hpp`; no runtime behavior.

## `sources/babeltrace/tests/lib/conds/utils.cpp`
- Purpose: shared implementation for condition-trigger programs: trigger listing, name uniqueness checking, crash-path setup, and dispatch.
- Key symbols/config: `CondTrigger` constructor prefixes `pre:`/`post:` in `condId` and builds stable trigger names; `SimpleCondTrigger` stores a callable; `disableCoreDumps()` uses `setrlimit`; `listCondTriggers()` emits JSON; `condMain()` supports `list` and `run`, unsets `BABELTRACE_EXEC_ON_ABORT`, disables core dumps, finds trigger by name, and invokes it.
- Dependencies/integration/risks: depends on `fmt`, `glib`, `nlohmann::json`, `babeltrace2`, and optional `setrlimit`. Important integration role: makes crash-based tests machine-readable and CI-friendly by suppressing custom abort hooks and core dumps.

## `sources/babeltrace/tests/lib/conds/utils.hpp`
- Purpose: shared types/helpers for defining and running condition triggers.
- Key symbols/config: abstract `CondTrigger`; `SimpleCondTrigger`; templated `RunInCondTrigger<RunInT>`; `RunInCompInitDelegator`; `makeRunInCompInitTrigger()`; `CondTriggers` alias; `condMain()` declaration.
- Dependencies/integration/risks: depends on Babeltrace C and C++ helper headers plus `RunIn`. Study note: trigger naming is derived from condition ID plus optional suffix, so uniqueness across all registrations matters.

## `sources/babeltrace/tests/lib/init-fail-plugin/plugin.cpp`
- Purpose: plugin whose initialize hook deliberately fails with a current-thread error cause.
- Key symbols/config: `plugin_init()` appends an unknown error cause with module `"plugin-init-fail"` and message `"This is the error message"`, then returns `BT_PLUGIN_INITIALIZE_FUNC_STATUS_ERROR`; plugin metadata is exported with `BT_PLUGIN_*` macros.
- Dependencies/integration/risks: depends on the C plugin ABI in `<babeltrace2/babeltrace.h>`. This is useful for testing plugin-load failure reporting and plugin module initialization semantics.

## `sources/babeltrace/tests/lib/plugins/minimal.c`
- Purpose: smallest C plugin module used to test plugin initialization/finalization hooks without component classes.
- Key symbols/config: `plugin_init()` sets env var `BT_TEST_PLUGIN_INITIALIZE_CALLED=1`; `plugin_finalize()` sets `BT_TEST_PLUGIN_FINALIZE_CALLED=1`; metadata exported through `BT_PLUGIN_*`.
- Dependencies/integration/risks: depends on `glib` for `g_setenv` and the C plugin ABI. Side effects are environment-variable based, which is simple but process-global.

## `sources/babeltrace/tests/lib/plugins/sfs.c`
- Purpose: C plugin exporting one source, one filter, and one sink component class, used to exercise low-level plugin metadata and component-class ABI paths.
- Key symbols/config: sink `sink_consume()` and `sink_get_supported_mip_versions()`; dummy message-iterator init/finalize/next methods for source/filter; filter `flt_query_method()` returns an array `[object, copied params]`; extensive `BT_PLUGIN_*` macros declare component descriptions, help text, version `1.2.3yes`, query method, and MIP support.
- Dependencies/integration/risks: depends on Babeltrace C API, `glib`, and `common/assert.h`. This file is ABI-relevant: macro usage defines exported plugin/component metadata and method tables, while the query method demonstrates ownership/copy rules for `bt_value` results.
