## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/capture.py`
Purpose: pytest’s per-test I/O capture plugin. It wires CLI capture selection into runtime stream/file-descriptor redirection, then attaches captured stdout/stderr to collection and test reports.

- Important symbols: `pytest_addoption()` adds `--capture` and `-s`; `CaptureManager` orchestrates global vs fixture capture; `CaptureFixture` backs `capsys`, `capsysbinary`, `capfd`, `capfdbinary`; `SysCapture*` swaps `sys.std*`; `FDCapture*` uses `os.dup2` on real FDs; `MultiCapture` coordinates stdin/stdout/stderr as a unit; `CaptureResult` is a tuple-like result carrier.
- Configuration/modes: supported methods are `fd`, `sys`, `no`, `tee-sys`; `tee-sys` mirrors writes to original streams while still buffering.
- Dependencies/integration: registered in `pytest_load_initial_conftests`; depends on `_pytest.config` hooks, `_pytest.fixtures.fixture`, report APIs via `item.add_report_section()`, and Windows-specific workarounds for `colorama` and `io._WindowsConsoleIO`.
- Risks: complex state machines (`initialized/started/suspended/done`) around capture objects; `FDCapture.writeorg()` hardcodes UTF-8 for text mode; Windows console and invalid-FD handling are subtle and platform-sensitive.
- Study notes: fixture capture takes precedence over global capture; `global_and_fixture_disabled()` is the escape hatch used by fixtures and debugging to temporarily restore real stdio.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/compat.py`
Purpose: version/behavior compatibility helpers used across pytest internals, especially introspection, safe attribute access, typing shims, and legacy path bridging.

- Important symbols: `LEGACY_PATH`/`legacy_path()` bridge `py.path.local`; `NOTSET` singleton is a typed sentinel; `getfuncargnames()` computes mandatory fixture/test args; `get_real_func()`/`get_real_method()` unwrap decorators while respecting pytest’s own wrapper boundary; `ascii_escaped()` normalizes bytes/unicode for display; `safe_getattr()` and `safe_isclass()` guard against hostile objects.
- Version shims: imports `importlib.metadata` conditionally; backports `nullcontext`, `final`, and `cached_property` for older Python.
- Dependencies/integration: relies on `inspect.signature`, `attr`, `py`, and `_pytest.outcomes.fail`; heavily used by fixture discovery, hook path compat, and reporting code.
- Risks: `get_real_func()` limits unwrapping to 100 layers and raises on cycles; argument introspection can fail for exotic callables and converts that into pytest failure.
- Study notes: `getfuncargnames()` deliberately strips mock-injected parameters and pseudo-bound method `self`/`cls`, which is central to fixture resolution correctness.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/config/__init__.py`
Purpose: central configuration and plugin-management layer. It builds `Config`, bootstraps builtin/default plugins, parses CLI/config files, loads `conftest.py`, and runs the top-level command flow.

- Important symbols: `main()` and `console_main()` are entrypoints; `ExitCode` enumerates canonical process exit statuses; `PytestPluginManager` extends `pluggy.PluginManager` with plugin arg handling, env loading, setuptools entrypoints, and conftest import logic; `Config` stores parsed options, ini values, cleanup callbacks, and hook proxies.
- Configuration flow: `_prepareconfig()` normalizes args and plugins; `Config._preparse()` merges `PYTEST_ADDOPTS`, ini `addopts`, assertion-rewrite setup, plugin autoload, env plugins, and initial conftest loading; `_initini()` determines `rootpath`, `inipath`, and ini schema defaults.
- Dependencies/integration: ties together `pluggy`, `_pytest.hookspec`, `_pytest.pathlib`, `_pytest.compat.importlib_metadata`, warning handling, assertion rewriting, and terminal reporting. Uses `PathAwareHookProxy` from `.compat`.
- Risks: startup order is delicate; late-loading conftests/options are reconciled via historic hooks; plugin blocking/unblocking via `-p` manipulates pluggy internals (`_name2plugin`); assertion rewrite discovery scans installed distributions.
- Study notes: `Config.getini()` caches coerced values by declared type; conftest loading is directory-ancestor based and caches per directory to reduce filesystem churn.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/config/argparsing.py`
Purpose: pytest’s argparse wrapper layer. It preserves pytest’s legacy option-group behavior, ini registration, and custom error/help formatting on top of `argparse`.

- Important symbols: `Parser` owns option groups and ini declarations; `OptionGroup` partitions help output and enforces short-option policy; `Argument` normalizes option metadata and old optparse-style types; `MyOptionParser` converts parse failures into `_pytest.config.exceptions.UsageError`; `DropShorterLongHelpFormatter` collapses duplicate long-option spellings in help.
- Configuration surface: `FILE_OR_DIR` positional gathers test targets; `addini()` registers ini schema including `paths`, `args`, `linelist`, `bool`.
- Dependencies/integration: used by `Config`; emits deprecation warnings from `_pytest.deprecated` for legacy `%default` and string `type=` forms; integrates with `_pytest._argcomplete`.
- Risks: `OptionGroup.addoption()` rejects lowercase short options for normal groups, reserving them for pytest core internals via `_addoption`; custom `_parse_optional()` backport for Python <3.9 changes argparse behavior and must remain aligned with CPython semantics.
- Study notes: `parse_args()` treats unknown non-dash tokens as extra `file_or_dir` targets, but unknown dash-prefixed tokens become hard usage errors with added contextual info.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/config/compat.py`
Purpose: hook-call compatibility shim for the transition from `py.path.local` hook arguments to `pathlib.Path`.

- Important symbols: `imply_paths_hooks` maps affected hook names to their new/legacy parameter names; `PathAwareHookProxy.__getattr__()` wraps only those hooks and injects/validates both `pathlib.Path` and `LEGACY_PATH`.
- Dependencies/integration: depends on `..compat.LEGACY_PATH`, `legacy_path()`, deprecation message `HOOK_LEGACY_PATH_ARG`, and `_pytest.nodes._check_path`; `Config` uses this proxy for `self.hook`.
- Risks: dual-argument compatibility means hooks can still be called with conflicting `path` and `fspath`; `_check_path()` is the guard against mismatched values.
- Study notes: wrapper is cached per hook name in `self.__dict__`, so cost is paid once and later calls bypass repeated wrapping.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/config/exceptions.py`
Purpose: tiny exception definitions for config/CLI control flow.

- Important symbols: `UsageError` signals bad invocation/configuration; `PrintHelp` aborts deeper parsing once help output should win.
- Dependencies/integration: `UsageError` is the canonical parse/config exception used by arg parsing, config discovery, plugin loading, and warning-filter parsing.
- Risks: minimal code, but these exceptions are part of pytest’s startup control flow and are intentionally non-generic.
- Study notes: `PrintHelp` is not a user-facing failure; it is consumed to skip the rest of argument validation after help is requested.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/config/findpaths.py`
Purpose: rootdir/config-file discovery and ini/toml/cfg parsing.

- Important symbols: `load_config_dict_from_file()` supports `.ini`, `.cfg`, `.toml`; `locate_config()` walks ancestors searching `pytest.ini`, `pyproject.toml`, `tox.ini`, `setup.cfg`; `determine_setup()` derives `rootdir`, `inipath`, and config dict from args/inifile/rootdir override.
- Configuration rules: `[pytest]` in `.ini`, `[tool:pytest]` in `.cfg`, `[tool.pytest.ini_options]` in TOML; empty `pytest.ini` still counts as authoritative config; `setup.cfg` with `[pytest]` hard-fails via `CFG_PYTEST_SECTION`.
- Dependencies/integration: uses `iniconfig`, `tomli`, `_pytest.pathlib.absolutepath/commonpath`, and `_pytest.outcomes.fail`; called from `Config._initini()`.
- Risks: path existence checks must tolerate OS-level invalid paths; TOML scalar values are stringified for legacy config compatibility, which can blur original types.
- Study notes: `determine_setup()` falls back through config files, `setup.py`, then common ancestors/cwd; explicit `--rootdir` overrides all auto-detection but must point to an existing directory.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/debugging.py`
Purpose: integration with `pdb` for `--pdb`, `--pdbcls`, and `--trace`, including capture suspension and post-mortem debugging.

- Important symbols: `pytest_addoption()` defines debugger flags; `pytest_configure()` replaces `pdb.set_trace` with `pytestPDB.set_trace`; `pytestPDB` owns debugger lifecycle, custom PDB subclass wrapping, and capture coordination; `PdbInvoke` enters post-mortem on failures; `PdbTrace`/`wrap_pytest_function_for_tracing()` inject immediate breakpoints into test calls.
- Dependencies/integration: tightly coupled to `CaptureManager`, terminal writer creation from `_pytest.config`, failure reports, and hook notifications `pytest_enter_pdb`/`pytest_leave_pdb`.
- Risks: monkeypatches global `pdb.set_trace`; nested debugging handled via `_recursive_debug`; custom `--pdbcls` import path parsing can fail at runtime and becomes `UsageError`.
- Study notes: wrapped PDB resumes capture only on `continue`; `do_quit` escalates to `outcomes.exit("Quitting debugger")`, making debugger exit a test-session control action rather than a raw `bdb.BdbQuit`.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/deprecated.py`
Purpose: central catalog of deprecation warnings/messages and the internal-access guard helper.

- Important symbols: warning constants such as `STRICT_OPTION`, `YIELD_FIXTURE`, `ARGUMENT_TYPE_STR`, `HOOK_LEGACY_PATH_ARG`; `DEPRECATED_EXTERNAL_PLUGINS` blocks redundant external plugins; `check_ispytest()` warns on private/internal API misuse.
- Dependencies/integration: imported broadly across parser, config, fixtures, hook compat, and plugin registration paths; warning payloads use `_pytest.warning_types`.
- Risks: warning strings encode compatibility contracts; changing names or message formats can affect downstream tests/plugins that assert on warnings.
- Study notes: `check_ispytest()` is the recurring pattern for soft-protecting private constructors/functions without immediately breaking external callers.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/doctest.py`
Purpose: doctest collection/execution plugin for Python modules and text files, with pytest-specific output checking, fixture injection, and reporting.

- Important symbols: `pytest_addoption()` registers doctest CLI/ini knobs; `pytest_collect_file()` turns matching `.py`, `.txt`, `.rst` into `DoctestModule` or `DoctestTextfile`; `DoctestItem` runs one doctest and formats failures; `_get_runner()` lazily creates a `PytestDoctestRunner`; `_get_checker()` lazily creates `LiteralsOutputChecker` supporting `ALLOW_UNICODE`, `ALLOW_BYTES`, `NUMBER`.
- Configuration: ini `doctest_optionflags`, `doctest_encoding`; flags `--doctest-modules`, `--doctest-report`, `--doctest-glob`, `--doctest-ignore-import-errors`, `--doctest-continue-on-failure`.
- Dependencies/integration: uses pytest fixtures via `_setup_fixtures()` and `doctest_namespace`; imports modules with `_pytest.pathlib.import_path`; coordinates with capture manager on Darwin; reuses terminal/report abstractions for doctest diffs.
- Risks: monkeypatches `inspect.unwrap` inside `_patch_unwrap_mock_aware()`; Darwin capture workaround flushes current captured output to real stdio; numeric-comparison logic rewrites matched substrings and depends on regex alignment of wanted vs got numbers.
- Study notes: `conftest.py` doctests are imported via pluginmanager’s `_importconftest()` path, not generic module import, so conftest import semantics stay consistent.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/faulthandler.py`
Purpose: enables Python `faulthandler` during pytest runs and optionally schedules traceback dumps for long-running tests.

- Important symbols: `pytest_addoption()` adds ini `faulthandler_timeout`; `pytest_configure()` duplicates stderr FD and enables `faulthandler` on that stream; `pytest_runtest_protocol()` schedules `dump_traceback_later()`/cancel around each test; `pytest_enter_pdb()` and `pytest_exception_interact()` cancel pending dumps before interactive debugging.
- Dependencies/integration: stores state in `Config.stash` using typed `StashKey`s; uses pytest hook ordering (`trylast`, `tryfirst`) to wrap runtest cleanly.
- Risks: `get_stderr_fileno()` falls back to `sys.__stderr__` when `sys.stderr` is non-FD-backed or monkeypatched; FD duplication and later restore must stay balanced to avoid leaking descriptors.
- Study notes: re-enables faulthandler on unconfigure only if it was originally enabled before pytest touched it.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/fixtures.py`
Purpose: core fixture system implementation: discovery, scoping, parametrization, dependency closure, request objects, execution, teardown, and lookup errors.

- Important symbols: `FixtureManager` indexes fixture defs and computes closures; `FixtureDef` stores one fixture factory plus scope/params/cache/finalizers; `FixtureRequest` and `SubRequest` resolve and execute fixtures dynamically; `FuncFixtureInfo` captures direct and transitive fixture requirements; `fixture()` / `FixtureFunctionMarker` implement the decorator; `pytest_fixture_setup()` is the main execution hook.
- Scoping/caching: `Scope`-based lookup via `get_scope_node()`/`get_scope_package()`; `FixtureDef.cached_result` caches either value or exception triple keyed by param identity/index; finalizers are chained so dependent fixtures tear down in reverse dependency order.
- Parametrization/integration: `pytest_generate_tests()` turns parametrized fixtures into indirect parametrization; `add_funcarg_pseudo_fixture_def()` synthesizes fixture defs for direct funcargs; `reorder_items()` groups tests to minimize high-scope fixture churn.
- Dependencies/integration: relies on `_pytest.compat` for arg introspection and unwrapping, `_pytest.mark.ParameterSet`, `_pytest.scope.Scope`, `_pytest.nodes`, session setup state, and plugin hook `pytest_fixture_post_finalizer`.
- Risks: scope mismatch detection is runtime and failure messages depend on call-stack inspection; `execute()` compares cache keys by identity, intentionally avoiding expensive/equality-sensitive `==`; fixture functions yielding more than once hard-fail during teardown.
- Study notes: fixture definitions from plugins without a location are inserted before conftest fixtures, but after other locationless fixtures; autouse fixtures are tracked by nodeid ancestry, not by filesystem traversal alone.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/freeze_support.py`
Purpose: utility for freezer tools such as `cx_Freeze` to enumerate pytest internal modules that should be bundled.

- Important symbols: `freeze_includes()` returns all discovered `_pytest` submodules; `_iter_all_modules()` recursively walks packages/modules using `pkgutil.iter_modules`.
- Dependencies/integration: runtime-imports `_pytest`, `pkgutil`, and `os`; output is just a list of dotted module names.
- Risks: recursive package walking assumes importable package layout on disk; dynamic/optional imports are not modeled, only physically discoverable modules.
- Study notes: recursion strips filesystem paths into import-style names by carrying a `prefix`.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/helpconfig.py`
Purpose: version/help/debug-config plugin. It adds CLI switches for help/version/plugin loading/debug tracing and renders extended help plus plugin metadata.

- Important symbols: `HelpAction` is a custom argparse action that raises `PrintHelp` only after preparse; `pytest_addoption()` defines `--version`, `-h/--help`, `-p`, `--traceconfig`, `--debug`, `-o/--override-ini`; `pytest_cmdline_parse()` enables tracing to a debug log; `pytest_cmdline_main()` short-circuits version/help execution; `showhelp()` prints parser help, ini schema, env vars, and marker/fixture hints.
- Dependencies/integration: depends on `Config`, `ExitCode`, `PrintHelp`, terminal reporter output, and pluginmanager distribution metadata from `list_plugin_distinfo()`.
- Risks: `--debug` truncates the target log file by opening with `"w"`; help behavior depends on `after_preparse` state so required-arg plugins do not break `--help`.
- Study notes: `showhelp()` uses the parser’s registered ini metadata rather than raw config files, so late-added options from plugins/conftests appear once loaded.
