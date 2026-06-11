## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/pytester.py`
- Purpose: vendored `pytester` support for black-box testing pytest itself and pytest plugins by creating isolated temp trees, mutating process state safely, running inner pytest sessions, and matching output/hook activity.
- Important symbols: `pytest_addoption` adds `--lsof`, `--runpytest`, and `pytester_example_dir`; `LsofFdLeakChecker` wraps `pytest_runtest_protocol` to compare open FDs before/after each test; `HookRecorder` and `RecordedHookCall` capture plugin hook traffic; `RunResult` normalizes stdout/stderr/exit-code parsing; `Pytester` is the core helper with file creation, collection helpers, in-process/subprocess execution, environment isolation, and `pexpect` spawning; `LineMatcher`/`LineComp` implement ordered/unordered glob/regex matching for output.
- Dependencies/configuration: heavy coupling to `_pytest.config`, `_pytest.main.Session`, `_pytest.capture`, `_pytest.pathlib`, `_pytest.reports`, `TempPathFactory`, `MonkeyPatch`, `Source`, and `iniconfig`; subprocess mode shells through `sys.executable -m pytest`; example copying depends on ini `pytester_example_dir` and marker `pytester_example_path`.
- Integration role: central test utility layer for pytest’s own suite and plugin ecosystem, bridging collection/reporting internals with a higher-level API that can synthesize tests, inspect hooks, and assert CLI-visible outcomes.
- Risks: global-state mutation is extensive (`cwd`, `sys.path`, `sys.modules`, env vars, capture); partial cleanup bugs would contaminate later tests; `HookRecorder.assert_contains` uses `eval` against caller locals and recorded kwargs; summary parsing depends on terminal output regexes; subprocess helpers assume filesystem-visible stdout/stderr temp files and platform-specific behavior; `runpytest_subprocess` only injects the first string plugin from `self.plugins`.
- Study notes: follow the isolation lifecycle in `Pytester.__init__`/`_finalize`; compare `inline_run`, `runpytest_inprocess`, and `runpytest_subprocess`; note how collection helpers (`getnode`, `getmodulecol`, `collect_by_name`) reuse real pytest session machinery rather than mocking it.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/pytester_assertions.py`
- Purpose: assertion helpers split out so they can benefit from pytest assertion rewriting, which `pytester.py` itself cannot because it is imported by `pytest`.
- Important symbols: `assertoutcome` compares counted passed/skipped/failed reports from `HookRecorder.listoutcomes`; `assert_outcomes` validates parsed terminal-summary noun counts including optional `warnings` and `deselected`.
- Dependencies/configuration: depends only on `_pytest.reports.CollectReport` and `TestReport` typing and is imported lazily from `pytester.py`.
- Integration role: provides the concrete equality assertions used by `HookRecorder.assertoutcome` and `RunResult.assert_outcomes`.
- Risks: strict dict equality means any caller-side mismatch in expected keys or parse logic fails hard; functionality is intentionally narrow and assumes upstream count extraction already normalized names such as `errors`/`warnings`.
- Study notes: useful mainly as the assertion-rewriting companion to `pytester`, not as an independent plugin surface.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/python.py`
- Purpose: core Python test discovery, xunit-style setup bridging, parametrization expansion, fixture-aware function item construction, and execution entrypoints for plain Python tests.
- Important symbols/configuration: ini keys `python_files`, `python_classes`, `python_functions`, and the long escape-disable flag control discovery and parametrized ID escaping; `pytest_collect_file`, `pytest_pycollect_makemodule`, and `pytest_pycollect_makeitem` build `Module`, `Package`, `Class`, and `Function`; `PyCollector.collect` walks `__dict__`/MRO in definition order while skipping `IGNORED_ATTRIBUTES`; `Metafunc.parametrize`, `CallSpec2`, `_find_parametrized_scope`, and `idmaker` drive collection-time cartesian expansion; `pytest_pyfunc_call` executes sync tests and skips unsupported async returns/functions.
- Dependencies/configuration: tightly bound to fixture manager internals, mark structures, node hierarchy, path import helpers, scope enum, traceback formatting, and collection hooks; imports test modules with configurable `--import-mode`.
- Integration role: this is one of pytest’s main execution backbones, turning Python files and objects into runnable `Item`s while reconciling fixtures, marks, parametrization, class/module/package setup, and reporting metadata.
- Risks: collection uses live attribute access and module import side effects; old-style xunit functions are wrapped via injected hidden fixtures, so fixture parsing order matters; string-based parameter IDs and escape settings directly affect nodeid stability; `Class.newinstance()` assumes zero-arg construction and explicitly rejects custom `__init__`/`__new__`; async support is intentionally delegated to plugins and otherwise skipped with warnings.
- Study notes: the key flow is `pytest_collect_file` -> `Module.collect`/`Class.collect` -> `PyCollector._genfunctions` -> `Function`; for parametrization, read `Metafunc.parametrize` alongside `CallSpec2.setmulti` and `idmaker`; for legacy behavior, note the xunit fixture injection helpers and `InstanceDummy` compatibility shim.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/python_api.py`
- Purpose: user-facing Python assertion helpers for approximate numeric comparison (`pytest.approx`) and exception checking (`pytest.raises`).
- Important symbols: `ApproxBase` plus concrete `ApproxScalar`, `ApproxDecimal`, `ApproxSequencelike`, `ApproxMapping`, and `ApproxNumpy`; `approx()` dispatches by expected-value shape/type; `RaisesContext` implements context-manager `raises`; `raises()` also supports legacy callable form.
- Dependencies/configuration: uses `_pytest._code.ExceptionInfo`, `fail`, numeric ABCs, `Decimal`, optional already-imported `numpy`, and regex matching for `match=`.
- Integration role: these helpers sit on the public pytest API surface and are reused indirectly by user tests, assertion rendering, and warning/error workflows.
- Risks: approximate comparison is asymmetric around the expected value; nested dicts/sequences are rejected in `_check_type`; `_as_numpy_array` only works if `numpy` is already imported and contains a suspicious `hasattr("obj", "__array_interface__")` check that reads like a bug or portability trap; `raises` callable form can be less readable and only checks exceptions thrown during the direct call.
- Study notes: for failure diagnostics, `_repr_compare` methods assemble mismatch tables; tolerance logic lives entirely in `ApproxScalar.tolerance`; `RaisesContext.__exit__` is the critical path for type narrowing and regex validation.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/python_path.py`
- Purpose: implements ini-driven `pythonpath` support by prepending configured paths to `sys.path` very early and removing them on unconfigure.
- Important symbols/configuration: `pytest_addoption` registers `pythonpath` as a `paths` ini entry; `pytest_load_initial_conftests` inserts paths in reverse order so the final order matches ini order; `pytest_unconfigure` removes those stringified paths from `sys.path`.
- Dependencies/configuration: relies on the public `pytest` hook decorators and `Config`/`Parser` API.
- Integration role: affects import resolution for the whole session before conftest loading and test collection, so it is part of pytest startup/bootstrap behavior.
- Risks: mutates global `sys.path`; removal is value-based and removes only the first matching string each time, so duplicate path strings or external mutations can leave path state inconsistent.
- Study notes: the early/late hook placement is the main design point here; behavior is intentionally minimal and global.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/recwarn.py`
- Purpose: warning-capture fixtures and helpers for asserting that code emits warnings, especially deprecations.
- Important symbols: fixture `recwarn`; helper frontends `deprecated_call` and `warns`; reusable `WarningsRecorder` built on `warnings.catch_warnings(record=True)`; `WarningsChecker` adds post-context validation for category and regex matching.
- Dependencies/configuration: uses `check_ispytest`, deprecation constant `WARNS_NONE_ARG`, `fail`, standard `warnings`, and regex compilation.
- Integration role: public testing API for warning assertions and an internal fixture exposed to test functions.
- Risks: category validation happens only if no exception escaped the `with` block; `WarningsChecker.__exit__` scans recorded warnings after the fact, so mixed warning streams can make matching subtle; `expected_warning=None` is deprecated via a warning, not an immediate error.
- Study notes: distinguish pure recording (`WarningsRecorder`) from asserting (`WarningsChecker`); `deprecated_call` is just a specialization of `warns` for deprecation categories.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/reports.py`
- Purpose: report model layer for collection and test execution, including terminal rendering, captured-output accessors, and JSON-like serialization/deserialization.
- Important symbols: `BaseReport` common API (`toterminal`, `longreprtext`, `caplog`, `capstdout`, `capstderr`, outcome helpers); `TestReport.from_item_and_call` converts runtime call state into user-visible outcomes/longrepr; `CollectReport` models collection-phase results; `_report_to_json` and `_report_kwargs_from_json` serialize rich traceback structures; `pytest_report_to_serializable`/`pytest_report_from_serializable` expose hook-level conversion.
- Dependencies/configuration: coupled to `_pytest._code` repr classes, `TerminalWriter`, node/report conventions, and `skip.Exception` semantics from runtest/collection.
- Integration role: shared data contract among runner, terminal reporting, plugins, and distributed/serialized reporting paths.
- Risks: serialization is marked experimental and only handles known repr entry types; collection results are deliberately dropped to `None` during JSON conversion; dynamic `extra` attributes mean plugin extensions can vary shape; terminal rendering relies on duck-typed `toterminal`.
- Study notes: `TestReport.from_item_and_call` is the key mapping from call outcome to `passed/failed/skipped`; follow `longrepr` handling for skip, setup/teardown failure, and rich exception reprs; xdist-style serialization logic lives here.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/runner.py`
- Purpose: default collect/setup/call/teardown protocol, timing capture, interactive-exception handling, and fixture-stack lifecycle for a pytest session.
- Important symbols/configuration: CLI options `--durations` and `--durations-min`; `pytest_runtest_protocol` and `runtestprotocol` orchestrate phases and log hooks; `call_and_report` and `call_runtest_hook` wrap hooks into `CallInfo`; `CallInfo.from_call` records result/exception/timing; `pytest_make_collect_report` builds `CollectReport`; `SetupState` manages collector/item setup stack and finalizers.
- Dependencies/configuration: depends on reports layer, `_pytest.timing`, `ExceptionInfo`, node interfaces, outcome exception types (`Exit`, `Skipped`, `TEST_OUTCOME`), and terminal hooks.
- Integration role: main execution engine between collected `Item`s/`Collector`s and report generation; most test running passes through this file’s hooks and helper classes.
- Risks: `SetupState` assumes stack consistency across items and rethrows only the first teardown exception; `pytest_runtest_call` mutates `sys.last_*` globals for postmortem debugging; environment variable `PYTEST_CURRENT_TEST` is globally updated per phase; interactive exception detection intentionally excludes skip/xfail-style control flow.
- Study notes: study `runtestprotocol` with `SetupState.teardown_exact` to understand fixture/collector teardown boundaries; `CallInfo` is the generic timing/error wrapper used both for collection and execution.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/scope.py`
- Purpose: central enum and utilities for fixture/test scope ordering.
- Important symbols: ordered `Scope` enum with `Function`, `Class`, `Module`, `Package`, `Session`; `next_lower`, `next_higher`, `__lt__`; `from_user` converts user strings to enum values with pytest-style failure messaging; `_ALL_SCOPES`, `_SCOPE_INDICES`, and `HIGH_SCOPES` precompute ordering helpers.
- Dependencies/configuration: intentionally lightweight to avoid circular imports; only pulls `fail` lazily in `from_user`.
- Integration role: shared across fixture resolution, parametrization scope inference, setup display indentation, and other lifecycle logic.
- Risks: ordering semantics are foundational, so any change ripples across fixture grouping and teardown behavior; `from_user` turns invalid input into test/session failure rather than a plain `ValueError`.
- Study notes: this file is small but central; compare its ordering with usage in `_find_parametrized_scope` and `setuponly._show_fixture_action`.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/setuponly.py`
- Purpose: implements `--setuponly`/`--setupshow` debug output so users can inspect fixture setup/teardown without running test bodies.
- Important symbols/configuration: CLI flags `--setuponly` and `--setupshow`; hookwrapper `pytest_fixture_setup` records parametrized fixture display state and prints `SETUP`; `pytest_fixture_post_finalizer` prints `TEARDOWN`; `_show_fixture_action` formats scope, dependencies, and cached param values; `pytest_cmdline_main` makes `--setuponly` imply `--setupshow`.
- Dependencies/configuration: coupled to fixture internals (`FixtureDef.cached_result`, `.ids`, `.argnames`, `SubRequest.param`) plus terminal/capture manager access and `Scope` ordering.
- Integration role: debugging/reporting plugin layered on fixture execution, not a collector or runner replacement.
- Risks: relies on nontrivial fixture internals like dynamically attached `cached_param`; suspends and resumes global capture around output, so capture-manager edge cases matter; output indentation depends on current `Scope` enum order.
- Study notes: contrast with `setupplan.py`: this file still performs real fixture setup/teardown, it only suppresses test execution.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/setupplan.py`
- Purpose: dry-run fixture/test planning mode for `--setupplan`, showing what would execute without actually performing fixture bodies or tests.
- Important symbols/configuration: CLI flag `--setupplan`; `pytest_fixture_setup` short-circuits fixture setup by stuffing a dummy `cached_result`; `pytest_cmdline_main` makes `--setupplan` imply both `setuponly` and `setupshow`.
- Dependencies/configuration: depends on fixture cache mechanics and on behavior provided by `setuponly` for visible reporting.
- Integration role: lightweight plugin that alters fixture setup semantics early enough to turn the run into a plan-only pass.
- Risks: uses a synthetic cached fixture result, so any code assuming genuine fixture side effects or values will not behave normally; correctness depends on downstream respecting cached fixture state without dereferencing meaningful values.
- Study notes: this plugin is intentionally tiny because it piggybacks on runner/setuponly infrastructure.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/skipping.py`
- Purpose: skip and xfail marker evaluation plus report rewriting for skipped, xfailed, and xpassed outcomes.
- Important symbols/configuration: CLI `--runxfail`; ini `xfail_strict`; `evaluate_condition` handles string `eval` or boolean conditions and enforces reason rules; `evaluate_skip_marks` and `evaluate_xfail_marks` return frozen `Skip`/`Xfail` records; `xfailed_key` stores per-item evaluation in `stash`; runtest hooks enforce skip/xfail behavior and mutate reports in `pytest_runtest_makereport`; `pytest_report_teststatus` maps xfail/xpass to terminal letters.
- Dependencies/configuration: depends on mark structures, `Item.iter_markers`, `CallInfo`, `BaseReport`, `stash.StashKey`, and outcome helpers `skip`, `xfail`, `fail`.
- Integration role: policy layer sitting on top of collection/runner/reporting that decides whether tests run and how their results are reclassified.
- Risks: string conditions are executed with `eval` against a synthesized namespace including plugin-provided dictionaries and test globals; misuse without `reason=` on boolean conditions becomes a hard failure; `--runxfail` monkeypatches `pytest.xfail`, which is intentionally hacky but global.
- Study notes: follow the three runtest hooks in order; note that xfail evaluation can be refreshed during call to support dynamically added marks; report outcome rewriting happens after execution, not before.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/stash.py`
- Purpose: small typed heterogeneous storage abstraction for attaching plugin/module-specific data to shared objects without key collisions.
- Important symbols: `StashKey[T]` provides unique typed keys; `Stash` wraps a private dict and exposes `__getitem__`, `__setitem__`, `get`, `setdefault`, `__delitem__`, `__contains__`, and `__len__`.
- Dependencies/configuration: no pytest runtime dependencies beyond consumers importing it.
- Integration role: cross-plugin coordination primitive; visible in this subset via `skipping.py` storing evaluated xfail state on items.
- Risks: type safety is static-only and enforced by casts, so runtime misuse is still possible; storage lifetime is tied entirely to the owning object.
- Study notes: intentionally minimal API; the design avoids string-key namespace collisions in plugin ecosystems.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/stepwise.py`
- Purpose: implements stepwise test execution, resuming from the last failing test across runs and optionally skipping the first repeated failure once.
- Important symbols/configuration: CLI flags `--sw/--stepwise` and `--sw-skip/--stepwise-skip`; cache key `STEPWISE_CACHE_DIR`; `pytest_configure` registers `StepwisePlugin`; `pytest_sessionfinish` clears cached failure when plugin is inactive; `StepwisePlugin` tracks `lastfailed`, prunes collected items before the failure point, updates `session.shouldstop` on failure, and persists state at session end.
- Dependencies/configuration: relies on pytest cache provider, `Session`, collection deselection hooks, and `TestReport` outcomes.
- Integration role: stateful session-control plugin layered on top of collection and runtest reporting.
- Risks: behavior depends on stable `nodeid` values across runs; if tests are renamed/reordered, the plugin falls back to not skipping; cache clearing when stepwise is disabled is global for this feature and may surprise users expecting persistence.
- Study notes: the main control points are `pytest_collection_modifyitems` for skipping already-passed items and `pytest_runtest_logreport` for capturing the next resume point.
