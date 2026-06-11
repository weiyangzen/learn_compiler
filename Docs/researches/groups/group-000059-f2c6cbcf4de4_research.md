## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/mark/expression.py`
- Purpose: parses and evaluates the boolean mini-language used by pytest `-k`/`-m` matching; empty input compiles to `False`, with precedence `not` > `and` > `or`.
- Key symbols/config: `TokenType`/`Token`, `ParseError` with 1-based column reporting, `Scanner.lex/accept/reject`, recursive-descent functions `expression/expr/and_expr/not_expr`, `IDENT_PREFIX="$"` to avoid Python keyword/name collisions, `Expression.compile/evaluate`.
- Dependencies/integration: builds a restricted Python `ast.Expression`, compiles it with `compile(..., mode="eval")`, and evaluates against `MatcherAdapter`, which turns identifier lookups back into `matcher(str)`.
- Risks/study notes: safety relies on the lexer/parser only emitting boolean AST nodes plus `ast.Name`, and `eval` runs with empty `__builtins__`; identifiers matching `or/and/not` are reserved as operators, and `MatcherAdapter.__iter__/__len__` are intentionally unimplemented because lookup is key-driven.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/mark/structures.py`
- Purpose: defines pytest’s mark model and mark application mechanics, including parametrization value wrapping via `ParameterSet`.
- Key symbols/config: `EMPTY_PARAMETERSET_OPTION`, `get_empty_parameterset_mark`, `ParameterSet.param/extract_from/_for_parametrize`, immutable `Mark` with `combined_with`, `MarkDecorator.__call__/with_args`, `MarkGenerator.__getattr__`, `NodeKeywords`.
- Dependencies/integration: ties into `Config.getini("markers")`, `Config.getini("empty_parameter_set_mark")`, collection errors via `Collector.CollectError`, failures via `_pytest.outcomes.fail`, and node keyword/marker lookup used later in collection and selection.
- Risks/study notes: empty parametrization can silently convert into skip/xfail or hard collection failure depending on ini; `Mark.combined_with` has special state for parametrization IDs; `MarkDecorator.__call__` distinguishes “decorate target” vs “accumulate arguments”, which is a subtle but central behavior.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/monkeypatch.py`
- Purpose: implements the `monkeypatch` fixture and the `MonkeyPatch` helper for reversible mutation of attributes, mappings, environment, `sys.path`, and CWD.
- Key symbols/config: fixture `monkeypatch()`, dotted-path helpers `resolve`, `annotated_getattr`, `derive_importpath`, sentinel `Notset/notset`, and `MonkeyPatch` methods `setattr/delattr/setitem/delitem/setenv/delenv/syspath_prepend/chdir/undo/context`.
- Dependencies/integration: uses `_pytest.fixtures.fixture` for fixture exposure, `pkg_resources.fixup_namespace_packages` and `importlib.invalidate_caches()` after `syspath_prepend`, and warns with `PytestWarning` for non-string env values.
- Risks/study notes: undo is stack-based and shared across all uses of the same fixture instance in a test invocation; class attribute patching deliberately captures raw `__dict__` entries to avoid descriptor surprises; `syspath_prepend` mutates global import state and is only safe because `undo()` restores snapshots.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/nodes.py`
- Purpose: core collection-tree abstractions for pytest, defining the shared behavior of collectors and runnable items plus path/nodeid handling and failure formatting.
- Key symbols/config: `iterparentnodeids`, `NodeMeta` enforcing `from_parent`, base `Node`, `Collector`, `FSCollector`, `File`, `Item`, `get_fslocation_from_item`, and path helpers `_imply_path/_check_path`.
- Dependencies/integration: depends on `Config`, `Session`, `_pytest._code` traceback/rendering types, `NodeKeywords`/`Mark`, `Stash`, and hooks via `self.session.gethookproxy(self.path)`; this is the base layer consumed by Python collection and plugins.
- Risks/study notes: direct construction is hard-failed via `NodeMeta.__call__`; there is ongoing `fspath` to `pathlib.Path` migration with deprecation warnings; `Item` warns about collector/item diamond inheritance; failure rendering explicitly guards against CWD changes so paths in tracebacks stay stable.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/nose.py`
- Purpose: compatibility plugin for nose-style `setup`/`teardown` on plain pytest `Function` items.
- Key symbols/config: hook `pytest_runtest_setup`, helper `call_optional`, exclusions for `TestCaseFunction`, and deprecation text via `NOSE_SUPPORT`.
- Dependencies/integration: uses `hookimpl(trylast=True)`, `getfixturemarker` to avoid double-running fixture-decorated methods, `Item.addfinalizer` for teardown registration, and depends on Python collection producing `_pytest.python.Function` items.
- Risks/study notes: only function-level behavior lives here; module/class nose bridges are handled elsewhere; any exception from `setup`/`teardown` is allowed to propagate; every successful nose-style call emits a deprecation warning.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/outcomes.py`
- Purpose: defines pytest’s control-flow exceptions and public helpers for skip/fail/xfail/exit/import-or-skip behavior.
- Key symbols/config: `OutcomeException` (inherits `BaseException`), subclasses `Skipped`, `Failed`, `Exit`, `XFailed`, decorator `_with_exception` attaching `.Exception` to helper callables, and helpers `exit/skip/fail/xfail/importorskip`.
- Dependencies/integration: used broadly across collection and runtime; deprecation flow for `msg=` comes from `KEYWORD_MSG_ARG`; `importorskip` checks versions via `packaging.version.Version`.
- Risks/study notes: `OutcomeException` being a `BaseException` avoids accidental swallowing by ordinary `except Exception`; `skip(..., allow_module_level=True)` is the only supported module-level collection skip path; deprecated `msg` and modern `reason` cannot be passed together.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/pastebin.py`
- Purpose: terminal-reporting plugin that can upload failed reports or full session logs to the `bpa.st` paste service.
- Key symbols/config: CLI option `--pastebin={failed,all}`, stash key `pastebinfile_key`, hooks `pytest_configure`, `pytest_unconfigure`, `pytest_terminal_summary`, and transport helper `create_new_paste`.
- Dependencies/integration: patches `terminalreporter._tw.write` to tee output into a temporary binary file, stores that handle in `Config.stash`, and uses `urllib` plus a regex over returned HTML to compute the final paste URL.
- Risks/study notes: relies on private reporter internals (`_tw.write`) and manual restoration via `del tr._tw.__dict__["write"]`; network failures become string error messages, not exceptions; behavior is intentionally skipped when no terminal reporter exists, such as worker processes.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/pathlib.py`
- Purpose: shared filesystem/import utilities for pytest, covering temp-dir lifecycle, safe recursive traversal/removal, path matching, and importing test modules from paths.
- Key symbols/config: deletion/cleanup helpers `rm_rf`, `on_rm_rf_error`, numbered-dir helpers `make_numbered_dir`, lockfile helpers `create_cleanup_lock/cleanup_numbered_dir`, matching helpers `fnmatch_ex/parts/bestrelpath`, traversal `scandir/visit/copytree`, and import logic `ImportMode`, `ImportPathMismatchError`, `import_path`, `module_name_from_path`, `insert_missing_modules`, `resolve_package_path`.
- Dependencies/integration: underpins test discovery/import in `_pytest.python`, temp-dir handling in `pytester`, and skip behavior via `_pytest.outcomes.skip`; uses `importlib`, `pathlib`, `shutil`, `atexit`, and platform-specific Windows handling.
- Risks/study notes: numbered-dir cleanup is explicitly best-effort and race-tolerant; `prepend`/`append` import modes permanently mutate `sys.path`, while `importlib` mode synthesizes intermediate modules in `sys.modules`; import mismatch protection can be disabled with `PY_IGNORE_IMPORTMISMATCH=1`.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/pytester.py`
- Purpose: pytest’s own black-box/integration testing harness, providing temp workspaces, file creation helpers, inline/subprocess execution, hook recording, and output matching.
- Key symbols/config: options `--lsof` and `--runpytest`, ini `pytester_example_dir`, `LsofFdLeakChecker`, fixtures `_pytest`, `pytester`, `_sys_snapshot`, `_config_for_test`, result types `RecordedHookCall`, `HookRecorder`, `RunResult`, and the main helper class `Pytester`.
- Dependencies/integration: composes many internals including `Config`, `Session`, `MonkeyPatch`, collectors/items, capture, temp-path factory, `make_numbered_dir`, and optional `pexpect`; it is the main consumer-facing API for testing pytest plugins.
- Risks/study notes: heavy global-state management is central here (`cwd`, `sys.path`, `sys.modules`, env vars), so snapshots/finalizers are critical; `runpytest_subprocess` only forwards string plugin names and only injects the first one with `-p`; `RunResult.parse_summary_nouns` depends on terminal-summary text shape, so it is intentionally coupled to reporter output.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/pytester_assertions.py`
- Purpose: tiny helper plugin that hosts assertion-rewritten helpers used by `pytester`, because `pytester` itself is imported too early for assertion rewriting.
- Key symbols/config: `assertoutcome` for tuple-based report counts and `assert_outcomes` for parsed terminal-summary dictionaries, with optional `warnings` and `deselected`.
- Dependencies/integration: consumes `CollectReport` and `TestReport`; called from `HookRecorder.assertoutcome` and `RunResult.assert_outcomes` in `_pytest.pytester`.
- Risks/study notes: assertions are strict equality checks over normalized count dictionaries, so callers must normalize absent keys to zero or opt into optional keys explicitly; functionality is intentionally narrow and stable.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/python.py`
- Purpose: main Python-specific collection and execution layer: discovers Python tests, imports test modules, bridges xUnit/nose-style setup, runs test callables, and implements parametrization machinery.
- Key symbols/config: CLI/ini config `python_files`, `python_classes`, `python_functions`, `disable_test_id_escaping_and_forfeit_all_rights_to_community_support`, hooks `pytest_collect_file`, `pytest_pycollect_makeitem`, `pytest_pyfunc_call`, `pytest_generate_tests`, node types `PyCollector`, `Module`, `Package`, `Class`, `Function`, `FunctionDefinition`, and parametrization types `IdMaker`, `CallSpec2`, `Metafunc`.
- Dependencies/integration: builds on `_pytest.nodes`, fixtures, markers from `_pytest.mark.structures`, import helpers from `_pytest.pathlib`, skip/fail outcomes, scope resolution, and config hooks; this is the layer that turns filesystem nodes into runnable Python `Item`s.
- Risks/study notes: async test functions are not run here and are skipped with warnings unless an async plugin intercepts; xUnit and nose compatibility is implemented by injecting hidden autouse fixtures or finalizers, which is subtle but important; collection rejects classes with custom `__init__`/`__new__`, warns on non-function objects and yield tests, and parametrization strictly validates argument names, indirect scope, and ID generation/uniqueness.
