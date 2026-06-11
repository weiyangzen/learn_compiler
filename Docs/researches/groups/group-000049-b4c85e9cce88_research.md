## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/hookspec.py`
- Purpose: central Pluggy hook specification file for pytest; it declares the contract builtin and third-party plugins implement across startup, collection, runtest, fixtures, reporting, warnings, skipping, and debugger/error handling.
- Important symbols/config: `hookspec = HookspecMarker("pytest")`; hooks use `historic=True`, `firstresult=True`, and `warn_on_impl=...` to control replay, short-circuiting, and deprecation warnings. The file also shows the path migration pattern by pairing new `Path` args with deprecated `LEGACY_PATH` args.
- Dependencies/integration/risk: depends on `pluggy`, pytest config/session/item/report types via `TYPE_CHECKING`, and deprecated warning constants. Study the hooks here as the ABI surface for the rest of this vendored pytest tree; signature drift, deprecated hooks (`pytest_cmdline_preparse`, `pytest_warning_captured`), and hookwrapper incompatibility notes are the main compatibility risks.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/junitxml.py`
- Purpose: builtin plugin that converts test and collection results into JUnit XML for CI consumers. It also exposes fixtures for adding per-test and per-suite metadata.
- Important symbols/config: `xml_key` stash entry, `bin_xml_escape`, `families` (`legacy`/`xunit1`/`xunit2`), `_NodeReporter`, and `LogXML`. CLI/ini surface is `--junitxml`, `--junitprefix`, `junit_suite_name`, `junit_logging`, `junit_log_passing_tests`, `junit_duration_report`, and `junit_family`.
- Dependencies/integration/risk: integrates by registering `LogXML` in `pytest_configure`, then consuming `pytest_runtest_logreport`, `pytest_collectreport`, `pytest_sessionfinish`, and summary hooks. Notable risks are xdist-ordering hacks via `open_reports`, attribute filtering under `xunit2`, the documented `record_testsuite_property` xdist limitation, and the fact `bin_xml_escape` is a user-visible sanitization scheme rather than true XML entity escaping.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/legacypath.py`
- Purpose: backward-compatibility layer for plugins/tests still expecting `py.path`-style objects while pytest internals move to `pathlib.Path`.
- Important symbols/config: `Testdir` wraps `Pytester`; `TempdirFactory` wraps `TempPathFactory`; helper shims expose legacy properties like `FixtureRequest.fspath`, `TerminalReporter.startdir`, `Config.rootdir/inifile/invocation_dir`, `Session.startdir`, `Node.fspath`, and `Cache.makedir`.
- Dependencies/integration/risk: relies heavily on `MonkeyPatch` in `pytest_load_initial_conftests` and `pytest_configure`, and conditionally registers `LegacyTmpdirPlugin`/`LegacyTestdirPlugin`. Main risks are monkeypatching core classes early, preserving deprecated semantics indefinitely, and special cases like `Config__getini_unknown_type("pathlist")` asserting `inipath` exists.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/logging.py`
- Purpose: logging capture/live logging/file logging plugin plus the `caplog` fixture implementation.
- Important symbols/config: CLI/ini options for `log_level`, `log_format`, `log_cli*`, `log_file*`, and `log_auto_indent`; core classes are `ColoredLevelFormatter`, `PercentStyleMultiline`, `LogCaptureHandler`, `LogCaptureFixture`, and `LoggingPlugin`. State is stored on items via `caplog_handler_key` and `caplog_records_key`.
- Dependencies/integration/risk: wraps session/collection/runtest hooks with `catching_logs`, adds per-phase report sections, and coordinates with `TerminalReporter` and `CaptureManager` for live output. Risks include root logger mutation, forced `verbose=1` when live logging is enabled, handler failures intentionally surfacing as test failures, and experimental APIs like `set_log_path`/color-level customization.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/main.py`
- Purpose: core command-line/session orchestration, default collection flow, and main runtest loop.
- Important symbols/config: `pytest_addoption` defines many top-level options (`--maxfail`, `--strict-*`, `--collectonly`, `--ignore*`, `--deselect`, `--import-mode`, `--basetemp`, etc.); `wrap_session`, `_main`, `pytest_collection`, `pytest_runtestloop`, `validate_basetemp`, `resolve_collection_argument`, and `Session` are the execution spine.
- Dependencies/integration/risk: depends on `Config`, `PytestPluginManager`, `nodes`, `collect_one_node`, `SetupState`, `FixtureManager`, and `_pytest.pathlib` helpers. Study `Session.collect/perform_collect/genitems/gethookproxy` for collection semantics; key risks are error-heavy control flow, conftest subset hook dispatch, duplicate path suppression, and import/path resolution behavior changing with `--pyargs`/`--import-mode`.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/mark/__init__.py`
- Purpose: public mark-selection layer for `-k`, `-m`, `--markers`, and `pytest.param(...)`.
- Important symbols/config: `param`, `KeywordMatcher`, `MarkMatcher`, `deselect_by_keyword`, `deselect_by_mark`, `_parse_expression`, and `old_mark_config_key`. Ini config includes `markers` and `empty_parameter_set_mark`.
- Dependencies/integration/risk: integrates at `pytest_collection_modifyitems` to filter collected items and at `pytest_configure`/`pytest_unconfigure` to swap `MARK_GEN._config`. Risks are deprecated `-k` syntaxes (`-k -expr`, trailing `:`), expression parse failures becoming `UsageError`, and the global mutable `MARK_GEN` configuration affecting mark validation behavior.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/mark/expression.py`
- Purpose: parser/compiler/evaluator for the boolean mini-language used by `-k` and `-m`.
- Important symbols/config: `TokenType`, `Token`, `Scanner`, recursive-descent functions (`expression`, `expr`, `and_expr`, `not_expr`), `IDENT_PREFIX`, `MatcherAdapter`, and `Expression.compile/evaluate`.
- Dependencies/integration/risk: uses `re` for lexing, builds a restricted Python `ast`, compiles it, then evaluates with empty `__builtins__` and a mapping-backed matcher. Good study target for syntax/semantics of selection expressions; risks are mostly around grammar quirks and the requirement that safety depends on only this parser generating the AST fed to `eval`.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/mark/structures.py`
- Purpose: core mark data model and parameterization helpers.
- Important symbols/config: `EMPTY_PARAMETERSET_OPTION`, `ParameterSet` and `_for_parametrize`, immutable `Mark`, `MarkDecorator`, `MarkGenerator`, `MARK_GEN`, `store_mark`, `get_unpacked_marks`, and `NodeKeywords`.
- Dependencies/integration/risk: ties into `Config.getini("markers")`, `outcomes.fail`, source-location helpers, and node keyword propagation. Main risks are legacy-friendly but loose parameter extraction, decorator-call ambiguity around bare callables/classes, and unknown-mark handling that can either warn or hard-fail depending on strict settings.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/monkeypatch.py`
- Purpose: fixture and utility class for reversible patching of attributes, mappings, env vars, `sys.path`, and current working directory.
- Important symbols/config: `monkeypatch` fixture, `resolve`, `derive_importpath`, `Notset`/`notset`, and `MonkeyPatch` methods `setattr`, `delattr`, `setitem`, `setenv`, `syspath_prepend`, `chdir`, `undo`, plus `context()`.
- Dependencies/integration/risk: uses `__import__`, optional `pkg_resources.fixup_namespace_packages`, and `importlib.invalidate_caches`; all state is kept in undo stacks. Risks are shared fixture scope within one test invocation, special handling for class descriptors, string import-path resolution errors, and implicit string coercion for non-string env values.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/nodes.py`
- Purpose: foundational collection-tree types and node metadata API used throughout pytest.
- Important symbols/config: `NodeMeta` enforces `from_parent`; `Node`, `Collector`, `FSCollector`, `File`, `Item`; helpers like `iterparentnodeids`, `get_fslocation_from_item`, and `SEP`. Nodes carry `path`, legacy `fspath`, `nodeid`, `keywords`, `own_markers`, `extra_keyword_matches`, and `stash`.
- Dependencies/integration/risk: integrates deeply with `Session`, hook dispatch via `ihook`, marker structures, traceback rendering, and warning/deprecation machinery. Major study points are nodeid/path derivation and failure rendering; risks are path/fspath migration churn, custom-node constructor compatibility, and the item/collector diamond-inheritance warning path.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/nose.py`
- Purpose: thin compatibility plugin for nose-style `setup`/`teardown` methods on pytest `Function` items.
- Important symbols/config: `pytest_runtest_setup` checks `Function` but excludes `TestCaseFunction`; `call_optional` invokes a named method only if it exists, is callable, and is not marked as a fixture.
- Dependencies/integration/risk: depends on `_pytest.python.Function`, `_pytest.unittest.TestCaseFunction`, and `getfixturemarker`. Risk surface is small but behavioral: only function-level nose hooks are handled here, exceptions from those hooks propagate normally, and module/class support is intentionally delegated elsewhere.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/outcomes.py`
- Purpose: defines pytest’s control-flow exceptions and public helpers for skipping, failing, exiting, xfail, and conditional imports.
- Important symbols/config: `OutcomeException`, `Skipped`, `Failed`, `Exit`, `XFailed`, `_with_exception`, and helpers `exit`, `skip`, `fail`, `xfail`, `importorskip`. Deprecated `msg` handling is centralized in `_resolve_msg_to_reason`.
- Dependencies/integration/risk: imported widely because these exceptions drive normal control flow; `importorskip` lazily uses `packaging.version.Version`. Risks include `BaseException`-based flow control bypassing generic `Exception` handlers, deprecation edge cases around `msg` vs `reason`, and module import/version checks changing collection behavior.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/pastebin.py`
- Purpose: terminal-reporting plugin that uploads either the whole session log or failed test reports to `bpaste`.
- Important symbols/config: `--pastebin {failed,all}`, `pastebinfile_key`, `pytest_configure` teeing `TerminalWriter.write`, `pytest_unconfigure` restoring it, `create_new_paste`, and `pytest_terminal_summary`.
- Dependencies/integration/risk: depends on `TerminalReporter`, `create_terminal_writer`, temp files, `urllib`, and network availability. Main risks are monkeypatching private terminal-writer internals, silent no-op behavior when no terminal reporter exists (for example worker nodes), and remote/network failures being surfaced as returned strings rather than structured exceptions.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/pathlib.py`
- Purpose: pytest-specific path utilities spanning temp-dir cleanup, import-by-path, glob/path matching, traversal, and copy helpers.
- Important symbols/config: cleanup/locking pipeline (`get_lock_path`, `rm_rf`, `make_numbered_dir_with_cleanup`, `cleanup_numbered_dir`), import machinery (`ImportMode`, `import_path`, `ImportPathMismatchError`, `module_name_from_path`, `resolve_package_path`), and generic helpers (`fnmatch_ex`, `visit`, `absolutepath`, `bestrelpath`, `copytree`).
- Dependencies/integration/risk: used by collection, tempdir handling, and import-mode logic; depends on `os`, `shutil`, `importlib`, `atexit`, `uuid`, and `skip`. Study notes: this file concentrates portability and race-handling logic; risks are Windows-specific path edge cases, best-effort symlink/cleanup behavior under concurrency, and permanent `sys.path` mutation in `prepend`/`append` import modes.
