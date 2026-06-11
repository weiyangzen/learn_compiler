## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/typing_extensions.py`
- Purpose: vendored `typing_extensions` backport layer, exposing modern typing constructs across Python 3.6+ with heavy version-gated fallbacks.
- Important symbols: compatibility exports in `__all__`; backported `Final`, `Literal`, `Protocol`, `TypedDict`, `Annotated`, `TypeAlias`, `ParamSpec`, `Concatenate`, `TypeGuard`, `LiteralString`, `Self`, `Never`, `Required`, `NotRequired`, `Unpack`, `TypeVarTuple`, plus helpers `get_origin`, `get_args`, `get_type_hints`, `assert_never`, `reveal_type`, `dataclass_transform`.
- Dependencies/config: depends almost entirely on `typing` internals (`_GenericAlias`, `_SpecialForm`, `_TypedDictMeta`, `_tp_cache`, `_type_check`, etc.) and branches on `sys.version_info`/`PEP_560`; also uses `collections`, `collections.abc`, `types`, `operator`, `abc`.
- Integration role: acts as a runtime/type-checker compatibility shim for vendored pytest-era code running on multiple Python minors; near the end it monkey-patches `typing._collect_type_vars` and `typing._check_generic` when `TypeVarTuple` is unavailable.
- Risks: extremely sensitive to private `typing` API drift; runtime behavior changes by Python version; protocol/TypedDict emulation is complex and easy to misread; monkey-patching `typing` can affect unrelated consumers in-process.
- Study notes: read this as a matrix of “stdlib has feature” vs “backport shim”; the key runtime subsystems are protocol support, TypedDict metadata, annotation stripping in `get_type_hints`, and variadic generic support (`Unpack`/`TypeVarTuple`).

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/zipp.py`
- Purpose: vendored zip-path utility exposing a `pathlib`-like `Path` API over `zipfile.ZipFile`.
- Important symbols: `_ancestry`/`_parents` path helpers, `CompleteDirs` (adds implied directory entries), `FastLookup` (cached `namelist`/lookup), `_pathlib_compat`, and the public `Path` class.
- Dependencies/config: built on `zipfile`, `posixpath`, `pathlib`, `io`, `itertools`, `contextlib`; uses `OrderedDict.fromkeys` as an ordered deduper for older Python.
- Integration role: lets vendored code treat zip contents as navigable paths with `iterdir`, `/` joins, `open`, `read_text`, `exists`, `is_dir`, and parent/name/suffix properties.
- Risks: `Path.__init__` mutates an existing `ZipFile`’s `__class__` to `FastLookup`/`CompleteDirs`; directory existence is synthetic, based on implied parents; path semantics are POSIX-inside-zip, not host-filesystem semantics.
- Study notes: the main design trick is making missing explicit directory entries appear present, then caching those derived names for fast `exists()` and `iterdir()`.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/__init__.py`
- Purpose: tiny package entrypoint exporting pytest version metadata.
- Important symbols: `__all__`, `__version__`, `version_tuple`; primary source is `._version`.
- Dependencies/config: guarded import from `._version`; fallback to `"unknown"` on broken installation.
- Integration role: gives other vendored modules a stable place to import version information.
- Risks: fallback version tuple is intentionally weak and only suitable for coarse comparisons.
- Study notes: there is no runtime logic beyond import-time version exposure.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/_argcomplete.py`
- Purpose: optional shell-completion integration for argparse via `argcomplete`.
- Important symbols: `FastFilesCompleter`, `filescompleter`, `try_argcomplete`.
- Dependencies/config: activated only when `_ARGCOMPLETE` is present in the environment; uses `glob`, `os.path`, `argparse`; if `argcomplete` import fails under completion mode, exits with `-1`.
- Integration role: intended to be called immediately before `ArgumentParser.parse_args()`, providing fast path/file completion and delegating full completion to `argcomplete.autocomplete`.
- Risks: behavior is import-time environment dependent; when inactive, `try_argcomplete` is a no-op and `filescompleter` is `None`; only bash-like path semantics are considered.
- Study notes: `FastFilesCompleter` strips a common leading directory prefix from matches so returned suggestions resemble shell completion rather than raw `glob` output.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/_code/__init__.py`
- Purpose: re-export surface for pytest’s code/traceback/source inspection utilities.
- Important symbols: `Code`, `ExceptionInfo`, `filter_traceback`, `Frame`, `getfslineno`, `Traceback`, `TracebackEntry`, `getrawcode`, `Source`.
- Dependencies/config: pure package-level imports from sibling `code` and `source` modules.
- Integration role: central import point for traceback formatting and source inspection internals.
- Risks: none in this file; complexity lives in the imported modules.
- Study notes: use this as the namespace map when tracing exception-reporting codepaths.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/_code/code.py`
- Purpose: core traceback/source-reporting machinery for pytest exception rendering.
- Important symbols: wrappers `Code`, `Frame`, `TracebackEntry`, `Traceback`; exception container `ExceptionInfo`; formatter stack `FormattedExcinfo`, `TerminalRepr`, `ExceptionChainRepr`, `ReprTraceback`, `ReprEntry`, `ReprFileLocation`, `ReprLocals`, `ReprFuncArgs`; helpers `getfslineno`, `filter_traceback`.
- Dependencies/config: depends on stdlib introspection (`inspect`, `traceback`, `ast`, `re`, `dataclasses`, `pathlib`) plus pytest internals (`_pytest._code.source`, `_pytest._io.TerminalWriter`, `_pytest._io.saferepr`, `_pytest.pathlib`, `_pytest.compat`, `_pytest.deprecated`) and `pluggy`; conditionally imports `BaseExceptionGroup` on Python < 3.11.
- Integration role: converts raw frames/tracebacks into filtered, syntax-highlighted, terminal-friendly representations; `ExceptionInfo.getrepr()` is the main high-level API.
- Risks: hidden-frame logic depends on user-controlled `__tracebackhide__`; recursion detection compares locals and may itself error; formatting branches heavily on style and Python exception chaining; `filter_traceback` hides pytest/pluggy internals by path ancestry.
- Study notes: the most important flow is `ExceptionInfo -> Traceback -> FormattedExcinfo.repr_excinfo -> Repr* -> TerminalWriter`; `TracebackEntry.getsource()` caches ASTs to avoid reparsing during report generation.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/_code/source.py`
- Purpose: immutable source-fragment abstraction plus AST-based statement range detection.
- Important symbols: `Source`, `findsource`, `getrawcode`, `deindent`, `get_statement_startend2`, `getstatementrange_ast`.
- Dependencies/config: uses `inspect` for source lookup and `BlockFinder`, `ast` for statement boundaries, `tokenize` for block trimming, `textwrap.dedent`, and `warnings` to suppress duplicate parse warnings.
- Integration role: backing layer for traceback display in `_pytest._code.code`, especially extracting the minimal statement around a failing line.
- Risks: AST parsing can fail on invalid/generated code; boundary correction is heuristic and depends on tokenizer/block-finder behavior; decorated defs/classes need explicit decorator handling.
- Study notes: `Source` is list-like and always deindents on construction; `getstatementrange_ast` first finds AST statement bounds, then adjusts for comments, blank lines, and indentation boundaries.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/_io/__init__.py`
- Purpose: small re-export module for terminal I/O helpers.
- Important symbols: `TerminalWriter`, `get_terminal_width`.
- Dependencies/config: imports from sibling `terminalwriter`.
- Integration role: simplifies imports for other pytest internals.
- Risks: none here.
- Study notes: this file is only a namespace shim.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/_io/saferepr.py`
- Purpose: safe, bounded stringification utilities for assertion output and traceback locals.
- Important symbols: `_try_repr_or_str`, `_format_repr_exception`, `_ellipsize`, `SafeRepr`, `safeformat`, `saferepr`, `saferepr_unlimited`, `AlwaysDispatchingPrettyPrinter`, `_pformat_dispatch`.
- Dependencies/config: uses `reprlib`, `pprint`, and typing helpers only.
- Integration role: protects pytest reporting from hostile/broken `__repr__` methods and from excessively large representations.
- Risks: output may differ from raw `repr`/`pformat`; exception formatting during repr fallback can itself recurse through another broken repr path, though guarded.
- Study notes: `SafeRepr.repr()` is the main defensive path; `_format_repr_exception` encodes “repr crashed” inline instead of propagating.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/_io/terminalwriter.py`
- Purpose: terminal/file writer with ANSI markup, separators, width handling, and optional Python syntax highlighting.
- Important symbols: `get_terminal_width`, `should_do_markup`, `TerminalWriter`, especially `markup`, `sep`, `write`, `line`, `_write_source`, `_highlight`.
- Dependencies/config: uses env vars `PY_COLORS`, `NO_COLOR`, `FORCE_COLOR`, `TERM`, `PYTEST_THEME_MODE`, `PYTEST_THEME`; optional integrations with `colorama` on Windows and `pygments` for highlighting; width calculation relies on sibling `wcwidth`.
- Integration role: final rendering backend for exception/traceback representations and general pytest terminal output.
- Risks: highlight path can raise `_pytest.config.exceptions.UsageError` for invalid theme env vars; Unicode write failures are downgraded to escaped ASCII; Windows output width is treated defensively.
- Study notes: `_write_source` separates indentation markers from source text so syntax highlighting does not corrupt traceback markers like `>` or `E`.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/_io/wcwidth.py`
- Purpose: local character/display width calculation for terminal formatting.
- Important symbols: cached `wcwidth`, aggregate `wcswidth`.
- Dependencies/config: uses `unicodedata` and `functools.lru_cache(100)`.
- Integration role: supports `TerminalWriter.width_of_current_line` and therefore wrapping/alignment decisions in terminal output.
- Risks: width heuristics are Unicode-category based and may not exactly match every terminal’s rendering behavior.
- Study notes: notable branches are ASCII fast path, zero-width format/control handling, combining marks, and East Asian full/wide width detection.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/_py/__init__.py`
- Purpose: empty package marker for vendored legacy `py`-style helpers.
- Important symbols: none.
- Dependencies/config: none.
- Integration role: enables sibling modules like `_py.error` and `_py.path` to live under a package namespace.
- Risks: none.
- Study notes: the absence of exports suggests consumers import concrete submodules directly.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/_py/error.py`
- Purpose: errno-specific exception layer wrapping OS/IO calls in py.path-compatible exceptions.
- Important symbols: base `Error`, `_winerrnomap`, `ErrorMaker`, module-level `checked_call`, `__getattr__` dynamic errno class exposure.
- Dependencies/config: uses `errno`, `os`, `sys`; typing support with `ParamSpec` under `TYPE_CHECKING`.
- Integration role: `_pytest._py.path` routes filesystem operations through `checked_call` so callers get stable, errno-named exception classes instead of raw `OSError`.
- Risks: on Windows, errno translation is heuristic via `_winerrnomap`; `checked_call` re-raises a new errno-specific class with reduced context (`f"{func.__name__}{args!r}"`).
- Study notes: exception classes are created lazily per errno and cached in `_errno2class`; module `__getattr__` makes names like `ENOENT` materialize on first use.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/_py/path.py`
- Purpose: vendored object-oriented local filesystem path implementation used for older pytest compatibility paths.
- Important symbols: `Checkers`, `Visitor`, `FNMatcher`, `Stat`, `LocalPath`, plus helpers `copychunked`, `copymode`, `copystat`, `isimportable`, alias `local = LocalPath`.
- Dependencies/config: broad stdlib filesystem/process imports (`os`, `io`, `importlib.util`, `fnmatch`, `uuid`, `atexit`, `warnings`, `contextmanager`, stat helpers) plus sibling `_py.error`.
- Integration role: provides path operations, traversal, import-by-path, tempdir management, copying/removal, and metadata access in a style older pytest internals/plugins may still consume.
- Risks: very large API surface with platform-specific branches; mutating filesystem helpers often wrap raw exceptions into custom ones; `pyimport` can mutate `sys.path` or `sys.modules`; tempdir numbering/lock logic is race-aware but still complex.
- Study notes: key subsystems are `check()`/`Checkers`, `visit()` traversal, `pyimport()` import semantics, and `make_numbered_dir()` multi-process tempdir allocation with `.lock` files and garbage pruning.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/_version.py`
- Purpose: generated version metadata module.
- Important symbols: `version`, `__version__`, `version_tuple`, `__version_tuple__`, `VERSION_TUPLE`.
- Dependencies/config: no imports at runtime; `TYPE_CHECKING = False` avoids typing-only imports in generated output.
- Integration role: authoritative source for vendored pytest version `7.4.3`.
- Risks: marked generated and not intended for manual edits.
- Study notes: simple constant assignment; tuple shape is `(7, 4, 3)` here.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/assertion/__init__.py`
- Purpose: assertion plugin entrypoint controlling assert rewriting, compare explanation hooks, and assertion-pass hooks.
- Important symbols: `pytest_addoption`, `register_assert_rewrite`, `DummyRewriteHook`, `AssertionState`, `install_importhook`, `pytest_collection`, `pytest_runtest_protocol`, `pytest_sessionfinish`, `pytest_assertrepr_compare`.
- Dependencies/config: uses `sys.meta_path` import hooks; imports `_pytest.assertion.rewrite`, `.truncate`, `.util`, `assertstate_key`, plus pytest config/hook types; INI option `enable_assertion_pass_hook` and CLI option `--assert` drive behavior.
- Integration role: installs `AssertionRewritingHook`, records state in `config.stash`, and temporarily wires `util._reprcompare` / `util._assertion_pass` around each test item.
- Risks: import rewriting must happen before target modules import; hook behavior is global-ish during test execution; compare output is escaped/truncated differently in rewrite mode (`%` doubled, newlines escaped).
- Study notes: the critical runtime path is `install_importhook()` during startup and `pytest_runtest_protocol()` during each test, where custom assertion explanation plumbing is injected and then restored.
