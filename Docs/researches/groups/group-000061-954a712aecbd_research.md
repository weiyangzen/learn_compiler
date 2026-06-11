## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/importlib_metadata/__init__.py`
- Purpose: main vendored `importlib_metadata` backport API. It discovers installed Python distributions, parses entry points/metadata, exposes convenience functions like `version()`, `files()`, `requires()`, and package-to-distribution mapping.
- Important symbols: `Distribution` abstract base with `read_text()`/`locate_file()` contract; `PathDistribution` filesystem implementation; `DistributionFinder`/`MetadataPathFinder` meta-path discovery; `EntryPoint` and `EntryPoints`; `PackagePath`/`FileHash`; `Prepared` name normalization; `Sectioned` mini parser for `entry_points.txt` and `requires.txt`.
- Dependencies/configuration: relies on sibling helpers (`_adapters`, `_collections`, `_compat`, `_functools`, `_itertools`, `_meta`, `_py39compat`, `_text` indirectly), stdlib `email/importlib/pathlib/csv`, and `zipp` for zip paths. `@install` mutates `sys.meta_path` to register `MetadataPathFinder`.
- Integration role: this is the compatibility layer pluggy later imports as `importlib_metadata` on Python <3.8. It bridges wheel/dist-info metadata, old egg-info metadata, and entry-point loading.
- Risks: heavy runtime dependence on filesystem layout and `sys.meta_path`; several compatibility/deprecation paths (`DeprecatedTuple`, `DeprecatedNonAbstract`) remain active; entry-point loading imports arbitrary modules; `files()` silently filters missing paths and may hide packaging defects.
- Study notes: follow the data flow `distributions()` -> `Distribution.discover()` -> `MetadataPathFinder._search_paths()` -> `PathDistribution`; then separately `Distribution.metadata`, `entry_points`, and `requires` for how higher-level packaging metadata is surfaced.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/importlib_metadata/_adapters.py`
- Purpose: adapts `email.message.Message` into metadata behavior expected by `importlib_metadata`.
- Important symbols: `Message` subclass repairs header indentation, exposes `json` view per PEP 566, and warns when `__getitem__` returns implicit `None`; `multiple_use_keys` marks headers that legally repeat.
- Dependencies: uses `_text.FoldedCase` for case-insensitive header keys and `_compat.pypy_partial` for warning stacklevel portability.
- Integration role: `Distribution.metadata` wraps parsed email metadata in this adapter, so downstream consumers get corrected header behavior and normalized JSON export.
- Risks: the adapter mutates `_headers` internals of `email.message.Message`, so it depends on CPython email implementation details; duplicate/malformed headers are tolerated more than strictly validated.
- Study notes: `json` is where metadata field multiplicity becomes structured Python data.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/importlib_metadata/_collections.py`
- Purpose: tiny helper container types used by parser/discovery code.
- Important symbols: `FreezableDefaultDict` disables mutation-by-miss after `freeze()`; `Pair` is a two-field namedtuple with `parse()` for `key=value` lines.
- Dependencies: stdlib `collections` only.
- Integration role: `Lookup` uses `FreezableDefaultDict` to build immutable-ish lookup tables; `Sectioned` uses `Pair` for section/value parsing.
- Risks: `freeze()` does not make the dict truly immutable, it only changes missing-key behavior; callers can still mutate existing lists.
- Study notes: these are performance/clarity helpers, not general-purpose data structures.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/importlib_metadata/_compat.py`
- Purpose: version/runtime compatibility helpers for the backport.
- Important symbols: `install()` decorator appends a finder to `sys.meta_path`; `disable_stdlib_finder()` monkey-patches stdlib finders; `NullFinder`; `pypy_partial()`; `StrPath` type alias.
- Dependencies: stdlib `os/sys/platform`, optional `typing_extensions.Protocol`.
- Integration role: `MetadataPathFinder` uses `@install`, so importing the package changes metadata discovery precedence.
- Risks: monkey-patching stdlib import machinery is invasive and can interact badly with other meta-path customizations; `disable_stdlib_finder()` matches on module name/attribute shape.
- Study notes: this file explains why the vendored backport can coexist with stdlib `importlib.metadata`.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/importlib_metadata/_functools.py`
- Purpose: small decorator utilities copied from `jaraco.functools`.
- Important symbols: `method_cache()` creates per-instance cached bound methods; `pass_none()` short-circuits wrapped calls when first arg is `None`.
- Dependencies: stdlib `types/functools`.
- Integration role: used throughout discovery/parsing to avoid repeated work (`FastPath.lookup`, `FoldedCase.lower`) and simplify optional pipelines (`files()`, requirement parsing).
- Risks: `method_cache()` rewrites the instance attribute on first call, so later monkey-patching/wrapping the same method can surprise callers.
- Study notes: `pass_none()` is central to the code’s “nullable pipeline” style.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/importlib_metadata/_itertools.py`
- Purpose: lightweight iterable helpers.
- Important symbols: `unique_everseen()` preserves order while deduplicating; `always_iterable()` normalizes scalars/`None`/iterables.
- Dependencies: stdlib `itertools.filterfalse`.
- Integration role: `_unique(distributions())` deduplicates distributions by normalized name; `_top_level_inferred()` safely iterates possibly-missing `dist.files`.
- Risks: `unique_everseen()` stores all seen keys in memory; `always_iterable()` treats strings/bytes specially by default, which callers must remember.
- Study notes: these utilities keep higher-level code branch-light.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/importlib_metadata/_meta.py`
- Purpose: typing protocols for metadata and simple path objects.
- Important symbols: `PackageMetadata` protocol models metadata accessors plus `.json`; `SimplePath` protocol captures the minimal path API `PathDistribution` requires.
- Dependencies: `_compat.Protocol`, typing overloads/typevars.
- Integration role: purely structural typing for the rest of the package.
- Risks: none at runtime beyond typing drift if implementations stop matching these protocols.
- Study notes: this file documents the intended abstraction boundaries more than behavior.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/importlib_metadata/_py39compat.py`
- Purpose: compatibility shims for older `Distribution`/`EntryPoint` objects lacking newer helpers.
- Important symbols: `normalized_name()` falls back to `Prepared.normalize`; `ep_matches()` reconstructs `EntryPoint` if needed.
- Dependencies: lazy imports back into package root to avoid cycles.
- Integration role: lets `EntryPoints.select()` and unique distribution filtering work across mixed implementations.
- Risks: assumes legacy objects still expose enough shape (`name`, `value`, `group`, `metadata`) to reconstruct behavior.
- Study notes: this is the bridge between newer API expectations and older object layouts.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/importlib_metadata/_text.py`
- Purpose: case-insensitive string type used for metadata keys.
- Important symbols: `FoldedCase` overrides comparison, hashing, containment, `index`, and `split`; `lower()` is per-instance cached with `method_cache`.
- Dependencies: stdlib `re`, local `_functools`.
- Integration role: enables case-insensitive metadata header handling without repeatedly lowercasing raw strings.
- Risks: asymmetric containment remains (`FoldedCase('x') in 'X'` is false), hence the `in_()` helper; subclassing `str` with altered equality/hash can surprise generic code.
- Study notes: useful to understand why metadata key sets in `_adapters` use wrapped strings.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/iniconfig/__init__.py`
- Purpose: simple INI parser API vendored for pytest config parsing.
- Important symbols: `IniConfig` loads file or provided text, builds `sections`, tracks line numbers, rejects duplicate sections/keys; `SectionWrapper` provides section-scoped access with typed `get()` overloads.
- Dependencies: local `_parse` tokenizer/parser and `ParseError`; stdlib `os`.
- Integration role: higher-level consumers get ordered iteration, source-line lookup, and optional conversion without needing a full `configparser`.
- Risks: intentionally minimal feature set; duplicates are fatal; no interpolation; order is preserved only via stored line numbers and sorted iteration.
- Study notes: constructor loop over `_parse.parse_lines()` is the main normalization/validation step.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/iniconfig/_parse.py`
- Purpose: low-level parser for INI lines.
- Important symbols: `_ParsedLine` tuples; `parse_lines()` handles section state, multiline continuations, and error cases; `_parseline()` distinguishes comments, section headers, assignments, and continuations; `COMMENTCHARS`/`iscommentline()`.
- Dependencies: local `ParseError`.
- Integration role: tokenizes raw text for `IniConfig`.
- Risks: section parsing trims inline comments only on header lines; continuation semantics are simple and can reject ambiguous files; `:` is disallowed inside key names if `=` form is used.
- Study notes: continuation records rewrite the previous parsed token in-place via tuple replacement.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/iniconfig/_version.py`
- Purpose: generated version metadata for vendored `iniconfig`.
- Important symbols: `__version__`, `version`, tuple aliases.
- Dependencies: none.
- Integration role: version introspection only.
- Risks: generated file, not logic-bearing.
- Study notes: identifies bundled `iniconfig` as `2.0.0`.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/iniconfig/exceptions.py`
- Purpose: defines parse exception with source context.
- Important symbols: `ParseError(path, lineno, msg)` and `__str__()` formatting as `path:line: msg`.
- Dependencies: typing-only `Final`.
- Integration role: shared failure type from `_parse` and `IniConfig`.
- Risks: line numbers are stored zero-based internally, so consumers should use `__str__()`/`lineof()` rather than raw `.lineno` unless they know that.
- Study notes: small but important for human-readable config diagnostics.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/packaging/__init__.py`
- Purpose: vendored package metadata/constants for `packaging`.
- Important symbols: `__version__ = "24.0"` and project metadata fields.
- Dependencies: none.
- Integration role: version/identity only; functional modules live elsewhere.
- Risks: none.
- Study notes: confirms the bundled `packaging` release.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/packaging/_elffile.py`
- Purpose: minimal ELF parser used for Linux platform tag detection.
- Important symbols: enums `EIClass`, `EIData`, `EMachine`; `ELFFile` reads ELF identification/header and exposes `interpreter` from `PT_INTERP`; `ELFInvalid`.
- Dependencies: stdlib `enum/os/struct`.
- Integration role: shared by `_manylinux` and `_musllinux` to inspect the running interpreter binary.
- Risks: intentionally partial ELF support; malformed/truncated files degrade via exceptions or skipped headers; architecture constants are limited to what packaging needs.
- Study notes: the `interpreter` property is the key ABI/runtime probe.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/packaging/_manylinux.py`
- Purpose: compute manylinux compatibility tags and ABI checks.
- Important symbols: `_parse_elf()` context manager; `_is_linux_armhf()`/`_is_linux_i686()`; glibc detection via `os.confstr` or `ctypes`; `_is_compatible()` honoring optional `_manylinux` module; `platform_tags()`.
- Dependencies: local `_elffile`, stdlib `os/sys/warnings/ctypes` optionally.
- Integration role: `packaging.tags._linux_platforms()` uses it to emit ordered manylinux tags before plain `linux_*`.
- Risks: runtime environment probing is platform-sensitive; `_LAST_GLIBC_MINOR` guesses future major-version minors; subprocess/global libc state can differ from wheel build assumptions.
- Study notes: focus on tag generation order and the `_LEGACY_MANYLINUX_MAP` fallback tags.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/packaging/_musllinux.py`
- Purpose: detect musl-linked interpreters and emit PEP 656 musllinux tags.
- Important symbols: `_parse_musl_version()`, cached `_get_musl_version(executable)`, `platform_tags()`.
- Dependencies: local `_elffile`, stdlib `subprocess/sys/re`.
- Integration role: complements `_manylinux` inside `packaging.tags._linux_platforms()`.
- Risks: executes the dynamic loader path discovered from ELF `PT_INTERP`; assumes musl prints a stable version banner on stderr.
- Study notes: this path is only active when the interpreter’s loader contains `"musl"`.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/packaging/_parser.py`
- Purpose: handwritten recursive-descent parser for PEP 508 requirements and marker expressions.
- Important symbols: AST-ish nodes `Variable`, `Value`, `Op`; `ParsedRequirement`; parsing entry points `parse_requirement()` and `parse_marker()`; helpers for extras, specifiers, markers, env vars, and quoted strings.
- Dependencies: local `_tokenizer.DEFAULT_RULES` and `Tokenizer`, stdlib `ast`.
- Integration role: `requirements.Requirement` and `markers.Marker` both build their internal structures from this parser.
- Risks: parser correctness depends on tokenizer token boundaries and custom error spans; recursive marker representation uses `Any` due to typing limits, so shape is convention-based.
- Study notes: requirement parsing splits into `name/extras` then either `@ URL` or specifier+marker, which matches PEP 508 structure.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/packaging/_structures.py`
- Purpose: sentinel ordering values for version comparison.
- Important symbols: singleton `Infinity` and `NegativeInfinity` with custom comparison semantics and negation.
- Dependencies: none.
- Integration role: `packaging.version._cmpkey()` uses them to sort absent pre/post/dev/local segments correctly.
- Risks: semantics are very specialized; only meaningful inside version sort keys.
- Study notes: this file is tiny but central to PEP 440 ordering edge cases.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/packaging/_tokenizer.py`
- Purpose: regex-driven tokenizer and syntax-error machinery for dependency/marker parsing.
- Important symbols: `Token`, `ParserSyntaxError`, `DEFAULT_RULES`, `Tokenizer` with `check()`, `expect()`, `read()`, `consume()`, `raise_syntax_error()`, and `enclosing_tokens()`.
- Dependencies: local `Specifier` regex fragments from `specifiers`, stdlib `re/contextlib/dataclasses`.
- Integration role: foundational lexer for `_parser`.
- Risks: `Tokenizer.check()` asserts that a previously matched token is consumed before another check, so parser logic is tightly coupled to state discipline; regexes import specifier internals.
- Study notes: `DEFAULT_RULES["SPECIFIER"]` is built from `Specifier`’s regex strings, reducing duplication but coupling parser and specifier grammar.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/packaging/markers.py`
- Purpose: parse, normalize, format, and evaluate environment markers from PEP 508.
- Important symbols: `Marker`, `InvalidMarker`, `UndefinedComparison`, `UndefinedEnvironmentName`; `default_environment()`; `_evaluate_markers()`; `_eval_op()` delegating to `Specifier` when possible.
- Dependencies: local `_parser`, `_tokenizer`, `specifiers`, `utils.canonicalize_name`, stdlib `platform/sys/os`.
- Integration role: requirements use `Marker` for conditional dependencies; evaluation decides whether dependencies apply in the current environment.
- Risks: marker AST is loosely typed; missing environment keys raise at evaluation time; `extra` normalization is special-cased and easy to overlook.
- Study notes: comparisons first try PEP 440 semantics through `Specifier`, then fall back to simple string operators.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/packaging/metadata.py`
- Purpose: parse and validate Python core metadata (`METADATA`/`PKG-INFO`) into structured and validated objects.
- Important symbols: `RawMetadata` typed dict; `parse_email()`; `Metadata` with descriptor-based `_Validator` fields; `InvalidMetadata`; backported `ExceptionGroup`; mapping tables between email header names and normalized keys.
- Dependencies: stdlib `email.*`, local `requirements`, `specifiers`, `utils`, `version`.
- Integration role: higher-level metadata consumers can parse raw RFC822-style metadata and get typed `Version`, `Requirement`, `SpecifierSet`, validated extras, etc.
- Risks: very permissive parse phase followed by validation phase; invalid/unparsed fields accumulate into `ExceptionGroup`; descriptor caching mutates `_raw` as fields are accessed.
- Study notes: the main split is `parse_email()` for lossy-but-structured extraction, then `Metadata.from_raw(..., validate=True)` for semantic enforcement.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/packaging/requirements.py`
- Purpose: object model for a single PEP 508 requirement string.
- Important symbols: `Requirement` parses `name`, `url`, `extras`, `specifier`, `marker`; `InvalidRequirement`; `_iter_parts()` canonical string rendering.
- Dependencies: local `_parser`, `Marker`, `SpecifierSet`, `canonicalize_name`.
- Integration role: used by `metadata.Metadata._process_requires_dist()` and any requirement handling in pytest’s vendored stack.
- Risks: constructor bypasses `Marker.__init__` by using `Marker.__new__` and directly assigning `_markers`, so marker invariants depend on parser output staying compatible.
- Study notes: equality/hash normalize distribution name but preserve extras/specifier/url/marker semantics.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/packaging/specifiers.py`
- Purpose: PEP 440 version specifier parsing, normalization, comparison, and filtering.
- Important symbols: `Specifier`, `SpecifierSet`, `InvalidSpecifier`, helper comparators for each operator, prerelease handling, and version-splitting/padding utilities for prefix matching.
- Dependencies: local `utils.canonicalize_version`, `version.Version`.
- Integration role: requirement markers, metadata validation, and dependency compatibility logic all rely on these classes.
- Risks: many subtle PEP 440 edge cases are encoded manually; `SpecifierSet.__str__()` order is normalized rather than input-preserving; prerelease fallback behavior in `filter()` is intentionally nontrivial.
- Study notes: understand `Specifier.contains()` first, then `SpecifierSet.contains()/filter()` for aggregate semantics.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/packaging/tags.py`
- Purpose: generate wheel compatibility tags for the running interpreter/platform.
- Important symbols: immutable `Tag`; `parse_tag()`; CPython ABI helpers (`_cpython_abis`, `_abi3_applies`); `cpython_tags()`, `generic_tags()`, `compatible_tags()`, `mac_platforms()`, `_linux_platforms()`, `sys_tags()`.
- Dependencies: local `_manylinux`, `_musllinux`; stdlib `platform/struct/subprocess/sysconfig/importlib.machinery`.
- Integration role: central ABI/platform compatibility engine for wheel selection logic.
- Risks: depends on runtime `sysconfig` and platform probes; macOS compatibility logic includes version probing subprocess for SDK quirks; ABI inference from `EXT_SUFFIX` is implementation-sensitive.
- Study notes: tag order is priority order, so consumers must preserve yielded sequence.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/packaging/utils.py`
- Purpose: filename parsing and normalization helpers for Python package artifacts.
- Important symbols: `canonicalize_name()`, `is_normalized_name()`, `canonicalize_version()`, `parse_wheel_filename()`, `parse_sdist_filename()`, error classes.
- Dependencies: local `tags.parse_tag`, `version.Version`.
- Integration role: supports wheel/sdist validation and standardized name/version normalization across the vendored packaging stack.
- Risks: wheel parsing assumes PEP 427 dash counts and simple project-name checks; build tag parsing is regex-based and strict; invalid versions raise packaging-specific exceptions.
- Study notes: `canonicalize_name()` implements PEP 503 normalization and is reused widely beyond filename parsing.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/packaging/version.py`
- Purpose: PEP 440 version parser and comparison implementation.
- Important symbols: `Version`, `InvalidVersion`, `parse()`, `_Version` parsed tuple, `_cmpkey()` sort key builder, `_parse_letter_version()`, `_parse_local_version()`, `VERSION_PATTERN`.
- Dependencies: local `_structures` sentinels, stdlib `re/itertools`.
- Integration role: foundational type used by specifiers, metadata validation, and filename parsing.
- Risks: comparison semantics are encoded through a custom tuple key and sentinel ordering, so small changes can break PEP 440 compliance; regex allows embedding by design and is not start/end anchored until wrapped in `Version._regex`.
- Study notes: the most important internal concept is `_cmpkey()`, which explains all ordering behavior.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/pluggy/__init__.py`
- Purpose: public export surface for vendored pluggy.
- Important symbols: conditionally loaded `__version__`, plus exported `PluginManager`, marker decorators, and `HookCallError`.
- Dependencies: local `_manager`, `_hooks`, `_result`, `_version`.
- Integration role: user-facing import entry point for pytest’s plugin system.
- Risks: version import fallback to `"unknown"` hides broken installation details.
- Study notes: real mechanics live in `_hooks`, `_callers`, and `_manager`.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/pluggy/_callers.py`
- Purpose: hook invocation engine.
- Important symbols: `_multicall()` executes hook implementations in reverse registration order, supports normal implementations, new-style `wrapper=True` generators, and old-style `hookwrapper=True` generators; `Teardown` union tracks wrapper resumptions.
- Dependencies: local `_result._Result`, `_result._raise_wrapfail`, `HookCallError`.
- Integration role: `PluginManager._hookexec()` delegates here for all actual 1:N hook dispatch.
- Risks: wrapper protocol is strict about exactly one `yield`; exception/result propagation differs between new-style and old-style wrappers; order-sensitive behavior is easy to break.
- Study notes: split the function mentally into setup loop, fast path for only new-style wrappers, and slow path with `_Result` compatibility.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/pluggy/_hooks.py`
- Purpose: definitions for hook markers, hook specifications/implementations, caller objects, and argument introspection.
- Important symbols: `HookspecMarker`, `HookimplMarker`, `_HookCaller`, `_SubsetHookCaller`, `HookImpl`, `HookSpec`, `varnames()`, `normalize_hookimpl_opts()`.
- Dependencies: stdlib `inspect/warnings/sys`, local `_Result` typing.
- Integration role: this is pluggy’s core model layer. `PluginManager` creates `HookImpl` and `_HookCaller` instances from these abstractions.
- Risks: relies on function attributes like `<project>_spec` and `<project>_impl`; `varnames()` strips implicit `self`/`obj` heuristically; historic hooks and wrapper hooks have specialized constraints.
- Study notes: `_HookCaller._add_hookimpl()` encodes execution ordering rules (`tryfirst`, `trylast`, wrappers vs non-wrappers).

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/pluggy/_manager.py`
- Purpose: plugin registration, validation, hook-spec wiring, entry-point loading, and tracing hooks.
- Important symbols: `PluginManager`; `PluginValidationError`; `DistFacade`; methods for `register()`, `unregister()`, `add_hookspecs()`, `check_pending()`, `load_setuptools_entrypoints()`, `enable_tracing()`, `subset_hook_caller()`.
- Dependencies: local `_callers._multicall`, `_hooks` model classes, `_result._Result`, `_tracing`; imports stdlib `importlib.metadata` or vendored `importlib_metadata` based on Python version.
- Integration role: top-level orchestration object for pytest/pluggy plugins and entry-point discovery.
- Risks: registration mutates multiple internal registries; validation is partly deferred until spec hookup or `check_pending()`; entry-point loading imports arbitrary plugin code; blocked-plugin state is represented by `name -> None`.
- Study notes: read `register()` and `_verify_hook()` together to understand discovery, ordering, and validation lifecycle.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/pluggy/_result.py`
- Purpose: hook outcome container and wrapper error helpers.
- Important symbols: `_Result` stores either result or exception, exposes `force_result()`, `force_exception()`, `get_result()`, `from_call()`; `_raise_wrapfail()`; `HookCallError`.
- Dependencies: stdlib traceback/generator typing only.
- Integration role: old-style wrappers and traced hook execution use `_Result` to pass mutable outcomes across layers.
- Risks: `_Result` intentionally mutates outcome state, so wrapper code can override earlier results/exceptions; `get_result()` re-raises captured exception with original traceback.
- Study notes: `_Result` is the compatibility mechanism that lets wrappers inspect and replace outcomes after inner hook execution.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/pluggy/_tracing.py`
- Purpose: simple hierarchical tracing facility for pluggy internals.
- Important symbols: `TagTracer` and `TagTracerSub`; writer/processor registration; indentation-aware `_format_message()`.
- Dependencies: stdlib typing only.
- Integration role: `PluginManager.enable_tracing()` uses this to emit hook call traces.
- Risks: formatting assumes `args[-1]` being a dict means structured extras; processor lookup is exact-tag only.
- Study notes: lightweight instrumentation, not a general logging framework.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/pluggy/_version.py`
- Purpose: generated version metadata for vendored pluggy.
- Important symbols: `__version__`, `version`, tuple aliases.
- Dependencies: none.
- Integration role: version introspection only.
- Risks: none.
- Study notes: identifies bundled `pluggy` as `1.2.0`.
