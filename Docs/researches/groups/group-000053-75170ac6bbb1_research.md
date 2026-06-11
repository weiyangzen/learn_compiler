## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_code/code.py`
Purpose: core introspection and exception-rendering layer for vendored `py`, wrapping Python code objects, frames, tracebacks, and exception formatting.

Important symbols/configuration: `Code`, `Frame`, `TracebackEntry`, `Traceback`, `ExceptionInfo`, `FormattedExcinfo`, terminal repr classes, `patch_builtins`/`unpatch_builtins`, and `getrawcode`. Formatting supports `short`, `long`, `native` traceback styles, optional locals/function args, relative vs absolute paths, and recursion detection via compiled `co_equal`.

Dependencies/integration: tightly coupled to `py.code.Source`, `py.path.local`, `py.io.saferepr`, `py.io.TerminalWriter`, and `traceback.format_exception`. `__tracebackhide__` is respected for filtering internal frames. This is the backbone behind assertion/debug output in pytest-era tooling.

Risks/study notes: heavy Python 2/3 compatibility branches; broad `except:` blocks intentionally avoid secondary failures during reporting; `patch_builtins` globally mutates `AssertionError` and `compile`; recursion detection evaluates locals equality, which can execute user `__eq__`; filename/path fallback may return raw strings instead of `LocalPath`.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_code/source.py`
Purpose: immutable source-fragment model plus helpers for extracting, deindenting, compiling, and mapping source statements.

Important symbols/configuration: `Source`, `compile_`, `getfslineno`, `findsource`, `getsource`, `deindent`, `getstatementrange_ast`, and legacy `getstatementrange_old`. `Source.compile` synthesizes pseudo-filenames and populates `linecache` so generated code retains traceback/source lookup support.

Dependencies/integration: uses `inspect`, `tokenize`, optional `_ast`, and `py.code.Code/getrawcode`. `getstatementrange_ast` feeds traceback display logic from `_code/code.py`.

Risks/study notes: AST path falls back to older parsing on `ValueError`; deindent logic tokenizes to avoid corrupting multiline literals but may still be lossy on malformed input; line numbers are 0-based internally; compile-time `SyntaxError` is rewrapped with reconstructed context, which changes exception surface.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_error.py`
Purpose: lazily generates errno-specific exception classes and wraps OS calls to normalize failures as `py.error.*`.

Important symbols/configuration: base `Error`, `_winerrnomap`, `ErrorMaker.__getattr__`, `_geterrnoclass`, and `checked_call`. Module instance `error = ErrorMaker('py.error')` is injected into `sys.modules`.

Dependencies/integration: depends on `errno`, `os.strerror`, and runtime `OSError`/`EnvironmentError`. Other path/process modules consistently call `py.error.checked_call(...)` to translate raw OS exceptions.

Risks/study notes: global module replacement is unusual but intentional; Windows mapping is partial and may re-raise unknown `WindowsError`; `checked_call` uses function name/args only in raised message, not original errno payload; Python 2 compatibility shows up via `EnvironmentError`/`WindowsError`.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_io/__init__.py`
Purpose: package marker for `py._io`.

Important symbols/configuration: none beyond the docstring.

Dependencies/integration: enables imports of sibling capture/saferepr/terminalwriter modules.

Risks/study notes: no executable logic.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_io/capture.py`
Purpose: stdout/stderr/stdin capture utilities, both at file-descriptor level and `sys.*` object level.

Important symbols/configuration: `FDCapture`, `StdCaptureFD`, `StdCapture`, `dupfile`, `EncodedFile`, `DontReadFromInput`, `TextIO`, `BytesIO`, and `devnullpath`. `patchsys` optionally swaps `sys.stdin/stdout/stderr`; `mixed=True` merges stderr into stdout.

Dependencies/integration: uses `os.dup/dup2`, `tempfile`, `StringIO`/`io`, and `py.builtin._totext`. This underpins test-output capture and integrates with terminal/reporting code.

Risks/study notes: descriptor manipulation is process-global; `done()`/`start()` ordering matters; stdin capture replaces reads with hard failure to avoid hangs; mixed text/bytes behavior differs by Python version; `writeorg` uses a temp file plus `dup2`, which is non-obvious and not thread-safe.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_io/saferepr.py`
Purpose: bounded, exception-safe `repr()` generation for arbitrary user objects.

Important symbols/configuration: `SafeRepr`, `_callhelper`, `repr_unicode`, `repr_instance`, and top-level `saferepr(obj, maxsize=240)`. Size limits are enforced via `maxstring`, `maxsize`, and `maxother`.

Dependencies/integration: subclasses stdlib `reprlib.Repr` via `py.builtin._tryimport('repr', 'reprlib')`. Used by traceback formatting and locals display to avoid cascading failures from broken `__repr__`.

Risks/study notes: deliberately swallows most exceptions from `repr`; fallback output includes exception type/message and object id; string truncation is middle-ellipsis, not prefix-only; Unicode handling has an explicit “narrow builds” caveat.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_io/terminalwriter.py`
Purpose: terminal/file output abstraction with ANSI/color handling, width tracking, and Windows console support.

Important symbols/configuration: `ansi_print`, `should_do_markup`, `TerminalWriter`, `Win32ConsoleWriter`, `WriteFile`, `write_out`, width helpers, and markup tables. Environment flags `PY_COLORS`, `NO_COLOR`, `TERM=dumb`, and terminal size determine behavior.

Dependencies/integration: uses `unicodedata`, optional `colorama` or `ctypes` on Windows, and `py.io.TextIO`. `FormattedExcinfo` and other display code write through this API.

Risks/study notes: terminal width is computed once into module-level `terminal_width` but `TerminalWriter.fullwidth` re-queries unless overridden; Windows has multiple output paths with different semantics; `reline()` only works when markup/TTY is enabled; Unicode fallback escapes on encode failure instead of raising.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_log/__init__.py`
Purpose: package marker for logging helpers.

Important symbols/configuration: none beyond the docstring.

Dependencies/integration: exposes `py._log.log` and `py._log.warning` as package contents.

Risks/study notes: no executable logic.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_log/log.py`
Purpose: simple producer/consumer logging system keyed by hierarchical keywords.

Important symbols/configuration: `Message`, `Producer`, `KeywordMapper`, `default_keywordmapper`, `setconsumer/getstate/setstate`, and consumers `File`, `Path`, `STDOUT`, `STDERR`, `Syslog`. `Producer.__getattr__` builds nested channels lazily.

Dependencies/integration: depends on `py.builtin.callable`, `sys.stdout/stderr`, and optional `syslog`. Meant for legacy `py.log` usage rather than stdlib `logging`.

Risks/study notes: global mutable `default_keywordmapper` means process-wide routing; producer names with `_` are rejected; no levels/formatters/locking; docstring itself flags the API as deprecated.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_log/warning.py`
Purpose: custom deprecation-warning utilities that attach file/line info and support versioned API warnings.

Important symbols/configuration: custom `DeprecationWarning`, `_apiwarn`, and `warn`. `_apiwarn` can accept a filename substring string for dynamic stack traversal.

Dependencies/integration: uses `sys._getframe`, `inspect.getfile`, `py.code.getrawcode`, `py.path.local`, and stdlib `warnings.warn_explicit`. Intended for library-level deprecation notices with precise locations.

Risks/study notes: shadows builtin `DeprecationWarning` with a custom subclass of the same name; filename normalization strips `.pyc/.pyo/$py.class`; stack walking is brittle if frame layout changes.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_path/__init__.py`
Purpose: package marker for unified filesystem/path APIs.

Important symbols/configuration: none beyond the docstring.

Dependencies/integration: groups path implementations under `py._path`.

Risks/study notes: no executable logic.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_path/cacheutil.py`
Purpose: cache primitives used by path backends, especially SVN path implementations.

Important symbols/configuration: `BasicCache`, `BuildcostAccessCache`, `WeightedCountingEntry`, `AgingCache`, and `AgingEntry`. `maxentries`, `prunenum`, and `maxseconds` control eviction.

Dependencies/integration: `svnurl.py` uses `BuildcostAccessCache` and `AgingCache` for directory listing caches.

Risks/study notes: docstring says multithread-safe, but implementation shows no locks; `BasicCache.getorbuild` may duplicate builds under races; eviction is weight-sorted and can remove multiple entries at once; `AgingEntry.weight` doubles as expiration timestamp.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_path/common.py`
Purpose: shared path abstractions: checker dispatch, traversal, matching, relative-path logic, and PEP 519 compatibility.

Important symbols/configuration: `fspath`, `Checkers`, `PathBase`, `Visitor`, `FNMatcher`, and `NeverRaised`. `PathBase.check()` supports a keyword mini-DSL like `file=1`, `notdir=1`, `fnmatch="*.py"`.

Dependencies/integration: base class for local and SVN path implementations; relies on `py.error` exceptions and `py.code.getrawcode` to inspect checker arity.

Risks/study notes: checker evaluation catches `ENOENT/ENOTDIR/EBUSY` specially; some behavior is OS-sensitive (`relto`, fnmatch separator rewriting); `visit()` recursion/filter semantics are compact but non-trivial; old-style `__cmp__` remains for compatibility.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_path/local.py`
Purpose: concrete local filesystem path implementation with file IO, traversal, import helpers, tempdir management, and OS metadata operations.

Important symbols/configuration: `LocalPath`, `Stat`, `PosixPath`, `getuserid/getgroupid`, `copychunked`, `copymode`, `copystat`, `isimportable`, and classmethods `mkdtemp`, `make_numbered_dir`, `sysfind`. `pyimport(..., ensuresyspath='importlib')` is a notable import mode for isolated `.py` files.

Dependencies/integration: extends `common.PathBase`, wraps most OS calls with `py.error.checked_call`, and is heavily used by traceback/source/capture/process modules.

Risks/study notes: rich but stateful API with many filesystem side effects; `make_numbered_dir` includes lockfile/GC logic and race handling; `pyimport` mutates `sys.path` and checks import mismatches against `__file__`; Windows and POSIX branches differ materially; broad exception swallowing appears in cleanup/GC code.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_path/svnurl.py`
Purpose: remote/URL-oriented Subversion path implementation built on external `svn` commands.

Important symbols/configuration: `SvnCommandPath`, caches `_lsrevcache/_lsnorevcache`, command wrappers `_svnwithrev/_svnwrite/_svncmdexecauth`, mutating ops `mkdir/copy/rename/remove/ensure`, directory listing parser `InfoSvnCommand`, and helpers `parse_time_with_missing_year`, `PathEntry`.

Dependencies/integration: depends on `py.process.cmdexec`, `py.path.local` for exports/tempdirs, `svnwc` shared helpers, and cacheutil caches. Used where repository URLs, not working copies, are being manipulated.

Risks/study notes: shell-command construction relies on custom escaping; cache invalidation is manual and partial; behavior depends on parsing human-oriented `svn` CLI output and error strings; immutable revision objects are enforced by raising `EINVAL`.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_path/svnwc.py`
Purpose: Subversion working-copy path implementation using external `svn` CLI, with status/info/log/property operations.

Important symbols/configuration: `SvnWCCommandPath`, `SvnPathBase`, `SvnAuth`, `RepoCache`, `WCStatus`, `XMLWCStatus`, `InfoSvnWCCommand`, `LogEntry`, and helpers like `fixlocale`, `path_to_fspath`, `url_from_path`, `make_recursive_propdict`. Status parsing supports both XML and plain-text fallbacks.

Dependencies/integration: builds on `common.PathBase` and `py.path.local`, uses `py.process.cmdexec`/`subprocess`, and shares URL/path logic with `svnurl.py`.

Risks/study notes: very CLI-output-dependent, including localized error-message matching; module comments explicitly note cache is not MT-safe; `_check_path` references `string.printable` but no `string` import is visible here, which looks like a latent bug in that helper path; many operations mutate working copy and external state directly.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_process/__init__.py`
Purpose: package marker for subprocess helpers.

Important symbols/configuration: none beyond the docstring.

Dependencies/integration: groups `cmdexec`, `forkedfunc`, and `killproc`.

Risks/study notes: no executable logic.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_process/cmdexec.py`
Purpose: convenience wrapper for shell command execution returning decoded stdout or raising a structured error.

Important symbols/configuration: `cmdexec(cmd)` and `ExecutionFailed`, exported as `cmdexec.Error`. Uses `shell=True`, captures both stdout and stderr, and decodes on Python 2 manually.

Dependencies/integration: used by SVN path backends and Windows process-kill fallback; extends `py.error.Error` for ecosystem-consistent exception handling.

Risks/study notes: always invokes a shell, so quoting/escaping burden is pushed to callers; non-zero exit codes raise even if stdout contains useful data; stderr is preserved on the exception object.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_process/forkedfunc.py`
Purpose: run a Python callable in a forked child process and collect return value plus captured stdout/stderr.

Important symbols/configuration: `ForkedFunc`, `Result`, `get_unbuffered_io`, and constant `EXITSTATUS_EXCEPTION = 3`. Child return values are serialized with `marshal` into temp files.

Dependencies/integration: uses `os.fork`, `py.path.local.mkdtemp`, and `py.code.ExceptionInfo` for crash reporting. Complements the capture/process stack for Unix-style isolation.

Risks/study notes: Unix-only by construction; `marshal` only supports a limited set of return types; child exceptions are collapsed into crash text on stderr plus exit status 3, not re-raised objects; tempdir cleanup depends on parent lifecycle and `__del__`.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_process/killproc.py`
Purpose: cross-platform process termination helper.

Important symbols/configuration: platform-specific `dokill` and public `kill(pid)`. Windows uses either `ctypes` `TerminateProcess` or `taskkill`; POSIX uses `os.kill(pid, 15)`.

Dependencies/integration: small utility under `py.process`.

Risks/study notes: sends SIGTERM on non-Windows, not SIGKILL; Windows fallback shells out; no wait/retry/verification logic.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_std.py`
Purpose: deprecated lazy importer for `py.std.<module>` access.

Important symbols/configuration: `PyStdIsDeprecatedWarning`, `Std`, and singleton `std`. `Std.__dict__ = sys.modules` makes attribute lookup mirror imported modules.

Dependencies/integration: uses stdlib `warnings` and `__import__`; preserves old `py.std` API surface.

Risks/study notes: warns on each missing module access path; global `sys.modules` binding is unusual; import failures become `AttributeError`, not `ImportError`.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_vendored_packages/__init__.py`
Purpose: package marker for vendored third-party packages.

Important symbols/configuration: none.

Dependencies/integration: parent package for vendored `apipkg` and `iniconfig`.

Risks/study notes: no executable logic.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_vendored_packages/apipkg/__init__.py`
Purpose: lazy-export package machinery used to present a curated API surface without eagerly importing all implementation modules.

Important symbols/configuration: `initpkg`, `importobj`, `ApiModule`, `AliasModule`, `distribution_version`, and `_py_abspath`. `ApiModule.__map__` stores unresolved import targets; `__onfirstaccess__` hook is special.

Dependencies/integration: works by replacing entries in `sys.modules` with `ApiModule` instances; relies on stdlib `ModuleType` and optional `pkg_resources`.

Risks/study notes: module-level metaprogramming is invasive; `__dict__` property forces eager loading when introspected; recursive imports are explicitly handled via best-effort `del` suppression; behavior can be surprising to debuggers/type tools.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_vendored_packages/apipkg/version.py`
Purpose: generated version metadata for vendored `apipkg`.

Important symbols/configuration: `version = '2.0.0'` and `version_tuple = (2, 0, 0)`.

Dependencies/integration: imported by `apipkg.__init__`.

Risks/study notes: marked generated and not intended for manual edits.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_vendored_packages/iniconfig/__init__.py`
Purpose: lightweight INI parser with section/key ordering and source-line tracking.

Important symbols/configuration: `ParseError`, `SectionWrapper`, `IniConfig`, `COMMENTCHARS`, and helper `iscommentline`. `IniConfig._parse` supports multiline value continuations via leading indentation.

Dependencies/integration: pure-Python parser with no external dependencies; vendored for config parsing.

Risks/study notes: intentionally simple and not a full `configparser` replacement; duplicate sections/keys are hard errors; comments inside section headers are stripped heuristically; line numbers are stored 0-based internally and exposed 1-based in messages.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_vendored_packages/iniconfig/__init__.pyi`
Purpose: type stub for vendored `iniconfig`.

Important symbols/configuration: typed declarations for `ParseError`, `SectionWrapper`, and `IniConfig`, including generic `get(..., convert=...)` signatures.

Dependencies/integration: mirrors the runtime module for static analysis.

Risks/study notes: stub omits parser internals/private methods; should be kept aligned with runtime semantics around defaults and optionals.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_version.py`
Purpose: generated version metadata for vendored `py`.

Important symbols/configuration: `version = '1.11.0'` and `version_tuple = (1, 11, 0)`.

Dependencies/integration: typical package-version single source.

Risks/study notes: generated file, no behavior.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_xmlgen.py`
Purpose: small XML/HTML generation and serialization library using Python objects as tag trees.

Important symbols/configuration: `NamespaceMetaclass`, `Tag`, `Namespace`, `HtmlTag`, `html`, `raw`, `SimpleUnicodeVisitor`, `HtmlVisitor`, and `escape`. HTML namespace whitelists allowed tag names and supports inline style via `html.Style`.

Dependencies/integration: pure-Python serializer; no external parser dependency. The generated objects serialize via `unicode()`/`str()` and visitor dispatch.

Risks/study notes: recursion detection is by object id; serialization rules differ between generic XML and HTML visitors; attribute ordering comes from `dir(tag.attr)`, so output order is not semantically curated; Python 2 compatibility helpers (`u`, custom `unicode`) remain embedded.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/error.pyi`
Purpose: type stub exposing the `py.error` errno exception surface.

Important symbols/configuration: `checked_call`, base `Error`, and a long list of errno-specific subclasses like `ENOENT`, `EEXIST`, `EACCES`, etc.

Dependencies/integration: matches the dynamic class-generation behavior from `_error.py` for type checkers.

Risks/study notes: runtime classes are created lazily, while the stub lists them eagerly; static surface may diverge from platform-specific runtime availability.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/iniconfig.pyi`
Purpose: top-level type stub re-export surface for `py.iniconfig`.

Important symbols/configuration: same public types as vendored `iniconfig` stub: `ParseError`, `SectionWrapper`, `IniConfig`.

Dependencies/integration: gives consumers a stable import-level typing entrypoint.

Risks/study notes: duplicates the vendored stub surface, so drift is possible if one changes without the other.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/io.pyi`
Purpose: type stub for IO helpers exposed under `py.io`.

Important symbols/configuration: declarations for capture classes, `dupfile`, `get_terminal_width`, `ansi_print`, `saferepr`, and `TerminalWriter`.

Dependencies/integration: matches `_io/capture.py`, `_io/saferepr.py`, and `_io/terminalwriter.py`.

Risks/study notes: comments admit imperfect typing for `dupfile`; `StdCapture.readouterr` return typing differs from runtime implementations in nuance; accuracy depends on vendored runtime staying unchanged.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/path.pyi`
Purpose: type stub for `py.path.local` and related path APIs.

Important symbols/configuration: `_FNMatcher`, `_Stat`, `local`, and placeholders `svnwc`, `svnurl`, `SvnAuth`. Covers large API surface including filesystem ops, imports, traversal, and tempdir helpers.

Dependencies/integration: corresponds mainly to `_path/common.py` and `_path/local.py`, with SVN classes left untyped as `Any`.

Risks/study notes: partial typing quality varies; several legacy methods remain present for compatibility; SVN-related surface is largely unstructured.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/test.py`
Purpose: compatibility shim for historic `py.test` entry/import behavior.

Important symbols/configuration: if run as `__main__`, executes `pytest.main()` and exits; otherwise inserts `pytest` into `sys.modules['py.test']`.

Dependencies/integration: bridges old `py.test` naming to modern `pytest`.

Risks/study notes: very small but import-side-effectful; relies entirely on external `pytest` package being importable.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/xml.pyi`
Purpose: type stub for XML/HTML generation helpers.

Important symbols/configuration: `raw`, metaclass-backed `Namespace`, `Tag`, `html.Style`, and `escape`.

Dependencies/integration: mirrors `_xmlgen.py` public API.

Risks/study notes: dynamic metaclass-driven tag creation is hard to type precisely; stub necessarily abstracts over runtime magic.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/pyparsing/__init__.py`
Purpose: package aggregator for vendored `pyparsing` 3.1.4, exporting parser classes, helpers, unicode support, and compatibility aliases.

Important symbols/configuration: `version_info`, `__version_info__`, `__version__`, `__all__`, and bulk imports from `.util`, `.exceptions`, `.actions`, `.core`, `.results`, `.helpers`, `.unicode`, `.testing`, `.common`. Compatibility synonyms like `pyparsing_common`, `pyparsing_unicode`, and camelCase aliases are maintained.

Dependencies/integration: this is the front door for the vendored parser package; downstream code imports grammar primitives from here rather than submodules directly.

Risks/study notes: heavy star-import/export design makes namespace shape broad and dynamic; version timestamp is embedded; actual parser behavior lives in submodules not shown here, so this file is mostly API assembly.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/pyparsing/actions.py`
Purpose: helper parse actions for vendored `pyparsing`, including one-shot actions, quote stripping, column validation, attribute filtering, and replacement transforms.

Important symbols/configuration: `OnlyOnce`, `match_only_at_col`, `replace_with`, `remove_quotes`, `with_attribute`, `with_class`, and compatibility aliases like `replaceWith`. `with_attribute.ANY_VALUE` is a sentinel for presence-only checks.

Dependencies/integration: depends on `ParseException`, `col`, and PEP8 compatibility helper `replaced_by_pep8`; intended to be attached to parser elements via `set_parse_action`.

Risks/study notes: parse actions raise `ParseException` directly to reject matches; `OnlyOnce` requires explicit `reset()` for reuse; HTML/XML attribute helpers assume token names already exist in parsed tag results.
