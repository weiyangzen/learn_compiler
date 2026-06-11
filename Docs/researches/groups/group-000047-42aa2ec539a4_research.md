## `sources/babeltrace/tests/utils/python/vendor/normand.py`
- Purpose: self-contained vendored Normand parser/generator and CLI for turning a compact DSL into binary data; supports bytes, strings, fixed-width numbers, LEB128, labels, offsets, alignment/fill, groups, repetition, conditionals, transforms, and macros.
- Important symbols: `TextLocation`, `ParseError`/`ParseErrorMessage`, item AST classes (`_Byte`, `_FlNum`, `_Rep`, `_Cond`, `_Trans`, `_MacroDef`, `_MacroExp`), `_Parser` for syntax parsing, `_Gen` for byte generation with deferred fixed-width label resolution, `ByteOrder`, `ParseResult`, and public `parse()`.
- Dependencies/integration: pure stdlib (`ast`, `re`, `struct`, `base64`, `gzip`, `bz2`, `quopri`, `argparse`); packaged under `tests/utils/python/vendor`, so it is meant to be reused by Python-side tests without external installs.
- Risks/study notes: expression evaluation uses `eval()` after AST name validation, but `_NodeVisitor` intentionally skips call target names, so callable access is comparatively permissive; fixed-width numbers over 8 bits require a byte order to be defined; deferred `_FlNum` resolution is blocked inside transformation blocks; parser error reporting is location-rich and stacked to preserve macro-expansion context.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/__init__.py`
- Purpose: minimal package initializer exporting vendored pytest version metadata.
- Important symbols: `__all__`, `__version__`, `version_tuple`; normal path imports from `._version`, fallback uses `"unknown"` for broken installations.
- Dependencies/integration: consumed by the rest of vendored `_pytest` for version-tagging and cache naming.
- Risks/study notes: no logic beyond safe fallback; version fallback exists specifically so partial/broken vendor trees still import.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/_argcomplete.py`
- Purpose: optional shell-completion shim around `argcomplete`, with a faster file completer for positional path arguments.
- Important symbols: `FastFilesCompleter`, `filescompleter`, `try_argcomplete(parser)`.
- Dependencies/integration: stdlib `argparse`, `glob`, `os`, `sys`; only activates when `_ARGCOMPLETE` is set in the environment, otherwise exports no-op completion hooks.
- Risks/study notes: import failure under completion mode exits `-1`; file completion behavior is intentionally Unix/bash-oriented and strips the already-typed directory prefix from returned candidates.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/_code/__init__.py`
- Purpose: public re-export surface for pytest’s code inspection and traceback/source helpers.
- Important symbols: `Code`, `Frame`, `Traceback`, `TracebackEntry`, `ExceptionInfo`, `Source`, `filter_traceback`, `getfslineno`, `getrawcode`.
- Dependencies/integration: thin façade over `code.py` and `source.py`, giving other vendored modules a stable import point.
- Risks/study notes: no local behavior; changes here affect package API shape only.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/_code/code.py`
- Purpose: core traceback/introspection/rendering subsystem for pytest; wraps Python code objects, frames, tracebacks, exception state, and terminal-friendly exception representations.
- Important symbols: `Code`, `Frame`, `TracebackEntry`, `Traceback`, `ExceptionInfo`, `FormattedExcinfo`, `TerminalRepr` plus `Repr*` classes, `getfslineno()`, and `filter_traceback()`.
- Dependencies/integration: depends on vendored `_pytest._code.source`, `_pytest._io.TerminalWriter`, safe repr helpers, `pluggy`, `attr`, and pytest compatibility/path helpers; this is the base used by assertion reporting and general exception display.
- Risks/study notes: many paths intentionally swallow exceptions to keep reporting robust; `Traceback.recursionindex()` compares frame locals and can itself fail, with fallback handling in `_truncate_recursive_traceback`; `filter_traceback()` hides pytest/pluggy internals by directory ancestry and drops generated-code frames.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/_code/source.py`
- Purpose: immutable source-fragment wrapper plus helpers for finding source, deindenting it, and computing statement ranges from AST/token boundaries.
- Important symbols: `Source`, `findsource()`, `getrawcode()`, `deindent()`, `get_statement_startend2()`, `getstatementrange_ast()`.
- Dependencies/integration: uses `inspect`, `ast`, `tokenize`, `textwrap`, `warnings`; consumed by traceback rendering to show the active statement rather than entire files.
- Risks/study notes: statement-boundary logic is heuristic and compensates for AST limitations with `inspect.BlockFinder`; decorated defs/classes and trailing comments/blank lines are explicitly handled.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/_io/__init__.py`
- Purpose: small export module for terminal I/O utilities.
- Important symbols: `TerminalWriter`, `get_terminal_width`.
- Dependencies/integration: re-exports from `terminalwriter.py`; used by traceback/cacheshow/reporting code.
- Risks/study notes: no behavior of its own.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/_io/saferepr.py`
- Purpose: safe object representation utilities that avoid crashing on broken `__repr__` and optionally limit output size.
- Important symbols: `_try_repr_or_str`, `_format_repr_exception`, `_ellipsize`, `SafeRepr`, `safeformat()`, `saferepr()`, `DEFAULT_REPR_MAX_SIZE`, `AlwaysDispatchingPrettyPrinter`, `_pformat_dispatch()`.
- Dependencies/integration: stdlib `reprlib` and `pprint`; used heavily by assertion explanations and traceback/local rendering.
- Risks/study notes: broad exception capture is deliberate so reporting never fails because of user objects; truncation is center-ellipsized, not tail-only; pretty-printer override forces type dispatch even when width would usually short-circuit.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/_io/terminalwriter.py`
- Purpose: terminal/file output helper with width handling, ANSI markup, and optional Python syntax highlighting.
- Important symbols: `get_terminal_width()`, `should_do_markup()`, `TerminalWriter` methods `markup`, `sep`, `write`, `line`, `_write_source`, `_highlight`.
- Dependencies/integration: uses vendored `wcwidth`, optional `colorama` on Windows, optional `pygments` for code highlighting, and `_pytest.config.exceptions.UsageError` for invalid theme env vars.
- Risks/study notes: color behavior is driven by `PY_COLORS`, `NO_COLOR`, `FORCE_COLOR`, `TERM`; Unicode write failures are escaped to ASCII instead of surfacing; highlighting is best-effort and disabled when markup is unavailable.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/_io/wcwidth.py`
- Purpose: lightweight terminal display-width calculation for characters and strings.
- Important symbols: cached `wcwidth(c)` and `wcswidth(s)`.
- Dependencies/integration: stdlib `unicodedata`, `functools.lru_cache`; used by `TerminalWriter.width_of_current_line`.
- Risks/study notes: implementation is intentionally small and rule-based, so it may not match every terminal’s Unicode-width behavior; returns `-1` for non-printable content.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/_version.py`
- Purpose: generated pytest version metadata.
- Important symbols: `version = '7.0.1'`, `version_tuple = (7, 0, 1)`.
- Dependencies/integration: consumed by package init and assertion rewrite pyc tag naming.
- Risks/study notes: marked generated by `setuptools_scm`; intended not to be hand-edited.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/assertion/__init__.py`
- Purpose: assertion plugin wiring for option registration, import-hook installation, assertion comparison hooks, and optional assertion-pass notifications.
- Important symbols: `pytest_addoption`, `register_assert_rewrite`, `DummyRewriteHook`, `AssertionState`, `install_importhook`, `pytest_collection`, `pytest_runtest_protocol`, `pytest_sessionfinish`, `pytest_assertrepr_compare`.
- Dependencies/integration: ties together `rewrite`, `truncate`, `util`, pytest hook machinery, and `Config`; this is the entry point that activates AST rewriting and per-test comparison behavior.
- Risks/study notes: `pytest_runtest_protocol` mutates module-global state in `util` for the duration of a test and restores it after `yield`; `register_assert_rewrite()` must run before target modules import, or rewriting is missed.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/assertion/rewrite.py`
- Purpose: pytest’s AST assertion rewriter and import hook, including rewritten-pyc cache management.
- Important symbols: `assertstate_key`, `PYTEST_TAG`/`PYC_TAIL`, `AssertionRewritingHook`, `_rewrite_test`, `_read_pyc`, `_write_pyc_fp`/`_write_pyc`, `rewrite_asserts()`, `_get_assertion_exprs()`, `AssertionRewriter`, `try_makedirs()`, `get_cache_dir()`.
- Dependencies/integration: built on `ast`, `importlib`, `marshal`, `tokenize`, vendored assertion `util`, pytest `Config`/`Session`, and path helpers; inserted into `sys.meta_path` by `install_importhook()` to rewrite test modules, `conftest.py`, and explicitly marked packages.
- Risks/study notes: rewriting is deliberately skipped for namespace packages, non-source loaders, unreadable files, and docstrings containing `PYTEST_DONT_REWRITE`; pyc writes are best-effort and intentionally ignore many filesystem failures; generated temp names use invalid identifier characters like `@py_assert...` to avoid source collisions inside AST-generated code.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/assertion/truncate.py`
- Purpose: truncation policy for large assertion explanations.
- Important symbols: `truncate_if_required`, `_should_truncate_item`, `_truncate_explanation`, `_truncate_by_char_count`, `DEFAULT_MAX_LINES`, `DEFAULT_MAX_CHARS`, `USAGE_MSG`.
- Dependencies/integration: relies on `util.running_on_ci()` and `Item.config.option.verbose`; called from assertion comparison/reporting paths before final formatting.
- Risks/study notes: default policy truncates unless verbosity is `-vv` or CI-like env vars are present; truncation preserves a final explanatory footer telling users how to expand output.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/assertion/util.py`
- Purpose: formatting and rich comparison helpers for assertion failures.
- Important symbols: global hook slots `_reprcompare`, `_assertion_pass`, `_config`; formatting pipeline `format_explanation`, `_split_explanation`, `_format_lines`; comparison dispatch `assertrepr_compare` and `_compare_eq_*` helpers; `running_on_ci()`.
- Dependencies/integration: uses vendored `_pytest._code.ExceptionInfo`, safe repr/pretty-print helpers, and pytest `outcomes`; called by rewritten asserts and by the assertion plugin hook bridge.
- Risks/study notes: many helpers intentionally invoke user `__repr__`, iteration, and equality code, so failures are caught and converted into fallback diagnostic text; verbosity and CI environment materially change diff detail.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/cacheprovider.py`
- Purpose: pytest cache plugin implementation, covering persisted key/value cache, last-failed/new-first scheduling, cache inspection, and the `cache` fixture.
- Important symbols: `Cache`, `LFPluginCollWrapper`, `LFPluginCollSkipfiles`, `LFPlugin`, `NFPlugin`, `pytest_addoption`, `pytest_cmdline_main`, `pytest_configure`, `cache` fixture, `pytest_report_header`, `cacheshow`.
- Dependencies/integration: uses JSON, filesystem paths, attr, pytest hooks/fixtures/reports, vendored `TerminalWriter`, and path utilities; integrates as a configured plugin that writes `.pytest_cache` metadata and reorders/deselects items based on prior runs.
- Risks/study notes: cache values must be JSON-serializable; corrupt/unreadable values are silently treated as misses; `lastfailed` path extraction is based on `nodeid.split("::")[0]`; file ordering for `--nf` depends on `st_mtime`, which can be coarse or unstable across filesystems.
