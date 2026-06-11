## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/terminal.py`
Purpose: pytest’s terminal UI/reporting plugin. It registers CLI/reporting options, translates reports into letters/words/colors, tracks collection/progress/warnings/stats, and prints headers, failures, warnings, short summaries, and final duration/status lines.

Important symbols/config: `pytest_addoption`, `getreportopt`, `pytest_report_teststatus`, `WarningReport`, and especially `TerminalReporter`, which owns `stats`, progress rendering, summary generation, and hook implementations for collection/session/test lifecycle. `console_output_style`, `--tb`, `--show-capture`, `-r`, verbosity, and warning toggles materially change behavior.

Dependencies/integration: deeply tied to pytest hook dispatch (`config.hook.*`), report objects (`BaseReport`, `CollectReport`, `TestReport`), terminal writer creation, path formatting, timing, and warning plumbing. It is the main sink for warning records emitted by `_pytest.warnings` and relies on other plugins to populate report fields like `wasxfail`, `sections`, and distributed execution metadata.

Risks/study notes: stateful rendering is fragile around TTY/non-TTY behavior, carriage-return rewrites, and xdist output paths. `summary_warnings` appears to set `_already_displayed_warnings = len(warning_reports)` instead of cumulative total, which is subtle to reason about if warnings are shown multiple times. Helper functions `_format_trimmed`, `_folded_skips`, `pluralize`, and `format_session_duration` are reusable formatting primitives worth tracing.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/threadexception.py`
Purpose: catches unhandled exceptions raised in background `threading.Thread`s during test phases and converts them into pytest warnings instead of silent stderr-side failures.

Important symbols/config: `catch_threading_exception` temporarily replaces `threading.excepthook`; `thread_exception_runtest_hook` wraps a phase and emits `pytest.PytestUnhandledThreadExceptionWarning` with formatted traceback text. The three hookwrappers attach this to setup/call/teardown with different priority (`trylast` in setup, `tryfirst` elsewhere).

Dependencies/integration: depends on Python’s `threading.excepthook`, `traceback.format_exception`, `warnings.warn`, and warning category definitions exposed through `pytest`. It integrates with `_pytest.warnings` and terminal reporting indirectly through the warning subsystem.

Risks/study notes: this globally swaps `threading.excepthook`, so overlapping thread activity from other plugins/framework code can be captured unexpectedly. It only records the last caught hook args in the context manager, so multiple thread failures in one wrapped phase may collapse to one warning.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/timing.py`
Purpose: stable indirection layer for time functions so tests that monkeypatch `time` do not corrupt pytest’s own runtime measurements.

Important symbols/config: re-exports `perf_counter`, `sleep`, and `time` from the stdlib and defines `__all__` accordingly. No configuration or hook logic.

Dependencies/integration: imported by terminal/session code for elapsed-time and throttled progress updates. It isolates internal callers from external monkeypatching of the `time` module name.

Risks/study notes: deliberately tiny, but correctness depends on other modules importing from `_pytest.timing` instead of `time` directly.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/tmpdir.py`
Purpose: session-scoped temporary directory factory and `tmp_path` fixtures using `pathlib.Path`.

Important symbols/config: `TempPathFactory` handles `--basetemp`, secure numbered directory creation, retention/cleanup, and user-specific temp roots. `pytest_configure` attaches `_tmp_path_factory` to `Config`; fixtures `tmp_path_factory` and `tmp_path` expose it; `_mk_tmp` sanitizes node names to 30 chars with non-word replacement.

Dependencies/integration: relies on `_pytest.pathlib` helpers (`make_numbered_dir`, `make_numbered_dir_with_cleanup`, `rm_rf`, `LOCK_TIMEOUT`), `MonkeyPatch` for config attachment, and fixture machinery. It is a core test resource provider used across pytest tests/plugins.

Risks/study notes: security-sensitive path handling is explicit: `_ensure_relative_to_basetemp` rejects escaping paths, Unix ownership/permission checks harden shared temp roots, and `--basetemp` forcibly removes any existing directory. The fallback username logic and Windows permission differences are worth noting.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/unittest.py`
Purpose: adapter layer letting pytest collect and run `unittest.TestCase`-style tests, including some Twisted Trial compatibility.

Important symbols/config: `pytest_pycollect_makeitem` detects unittest subclasses; `UnitTestCase.collect` discovers methods via `TestLoader`; `_make_xunit_fixture` injects hidden autouse fixtures for `setUpClass`/`tearDownClass` and `setup_method`/`teardown_method`; `TestCaseFunction` acts as both pytest item and pseudo-`unittest.TestResult`, translating unittest callbacks into pytest exceptions.

Dependencies/integration: couples pytest collection/runtest hooks, fixture manager, debugging wrapper, skip/xfail/fail/exit outcomes, and stdlib `unittest`. `pytest_runtest_makereport` injects stored exception info into pytest reports. `pytest_runtest_protocol` monkeypatches Twisted’s `Failure.__init__` to preserve raw excinfo.

Risks/study notes: subtle lifecycle behavior exists around postponed `tearDown` under `--pdb`, async tests delegated back to unittest, and pruning unittest frames from tracebacks. Trial support patches global Twisted state temporarily, so it is compatibility-heavy and potentially brittle.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/unraisableexception.py`
Purpose: captures “unraisable” exceptions reported through `sys.unraisablehook` during test phases and surfaces them as pytest warnings.

Important symbols/config: `catch_unraisable_exception` temporarily replaces `sys.unraisablehook`; `unraisable_exception_runtest_hook` formats object/error context and emits `pytest.PytestUnraisableExceptionWarning`. All three runtest phases are wrapped with `tryfirst=True`.

Dependencies/integration: depends on Python’s `sys.unraisablehook`, traceback formatting, and the pytest warning category hierarchy. Reporting flows through `_pytest.warnings` and terminal warning summaries.

Risks/study notes: like the thread hook wrapper, this mutates a process-global hook and only stores one captured event. Object reprs in the message can themselves be noisy or side-effectful, though the code just uses `!r` on the captured object.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/warning_types.py`
Purpose: central warning category definitions used across pytest internals plus a tiny runtime-formatting helper.

Important symbols/config: hierarchy rooted at `PytestWarning`; specific categories include config/collection/deprecation/experimental/unraisable/thread warnings. `PytestExperimentalApiWarning.simple()` builds a standard message. `UnformattedWarning` stores `(category, template)` and formats later.

Dependencies/integration: imported by warning emitters and exposed through the public `pytest` namespace via `__module__ = "pytest"`. Uses `attr.s` for `UnformattedWarning`, so vendored pytest depends on vendored attrs here.

Risks/study notes: versioned deprecation categories (`PytestRemovedIn7Warning`, `PytestRemovedIn8Warning`) are policy knobs used by `_pytest.warnings` filters. The `__module__` rewriting matters for public API identity and user-facing warning display.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/warnings.py`
Purpose: warning capture/filtering plugin for config, collection, runtest, terminal summary, and session finish phases.

Important symbols/config: `catch_warnings_for_item` applies ini/CLI/mark-based warning filters, forces deprecations visible by default when Python warnoptions are unset, escalates `PytestRemovedIn7Warning` to errors, and replays captured warnings via `pytest_warning_captured` and `pytest_warning_recorded` historic hooks. `warning_record_to_str` turns a `WarningMessage` into formatted text.

Dependencies/integration: uses `apply_warning_filters`, `parse_warning_filter`, hookwrappers on session/runtest phases, and `TerminalReporter` only for typing/reference. It feeds `TerminalReporter.pytest_warning_recorded`, which stores `WarningReport`s for summaries.

Risks/study notes: the code emits both old and new warning hooks for compatibility. Mark-based filters are applied after global filters for each item, and warnings captured during terminal summary/session finish are intentionally treated as `"config"`-time warnings.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/__init__.py`
Purpose: public runtime entrypoint for vendored `attrs`, re-exporting classic and next-gen APIs, metadata, aliases, and version info.

Important symbols/config: exports `attrs/attrib`, `define/field/frozen/mutable`, helpers like `asdict/evolve/fields`, config toggles, and comparison builders. Aliases `s`, `ib`, `attr`, `attributes`, and `dataclass = partial(attrs, auto_attribs=True)` preserve legacy ergonomics.

Dependencies/integration: pulls together internals from `_make`, `_next_gen`, `_funcs`, `_cmp`, and `_version_info`. Pytest internals use `attr.s` and `attr.ib` directly, so this vendored package is part of pytest’s implementation surface inside the repository subset.

Risks/study notes: Python 3.6 deprecation warning is emitted at import time on old interpreters. `__all__` defines the supported public surface; matching this against `.pyi` is important for typing/runtime consistency.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/__init__.pyi`
Purpose: typing stub for the public `attr` package API.

Important symbols/config: defines the public overload-heavy signatures for `attrib`, `field`, `attrs`, `define`, `Factory`, collection helpers, validator/converter/filter types, and the `Attribute` model. It also exposes `__dataclass_transform__` so static analyzers treat attrs decorators like dataclass-like transforms.

Dependencies/integration: references internal stub types from `setters`, `_typing_compat`, and `_version_info`; conditionally imports `TypeGuard`/`Literal` by Python version. This is tooling-facing rather than runtime-facing.

Risks/study notes: the stub intentionally “lies” in places (`Factory`, `attrib`) to improve inference ergonomics. Many overloads encode attrs semantics more precisely than runtime code comments do, so it is useful for understanding intended API contracts.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/_cmp.py`
Purpose: builds lightweight wrapper classes used to customize field comparison behavior for attrs fields.

Important symbols/config: `cmp_using` synthesizes a new class with `value` slot, optional `__eq__/__ne__/__lt__/...`, same-type requirements, and optional `functools.total_ordering`. `_make_operator` wraps supplied comparator callables; `_check_same_type` enforces underlying `value` class identity.

Dependencies/integration: imports `_make_ne` from `attr._make` for consistent `__ne__`. Returned classes are intended for `attr.ib(eq=..., order=..., cmp=...)` customization.

Risks/study notes: if ordering methods are partially supplied without `eq`, it raises `ValueError`. Comparison is on wrapped `.value`, not wrapper instance identity, and type checks look at `other.value.__class__`, so wrapper misuse can produce surprising `NotImplemented`.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/_cmp.pyi`
Purpose: stub for `cmp_using`.

Important symbols/config: exposes a simple callable signature returning `Type`; comparator arguments are `Callable[[Any, Any], bool]` and optional.

Dependencies/integration: supports static typing for comparison customization used via public attrs APIs.

Risks/study notes: the stub is intentionally shallow and does not model the generated class’s `value` attribute or operator methods.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/_compat.py`
Purpose: interpreter-compatibility utilities for attrs internals.

Important symbols/config: runtime flags `PYPY`, `PY310`, `PY_3_12_PLUS`; `_AnnotationExtractor` introspects callable parameter/return annotations safely; `make_set_closure_cell` builds the closure-rewriting primitive used when cloning slotted classes; `repr_context` is a thread-local recursion guard for generated `__repr__`.

Dependencies/integration: `_make.py` relies on `set_closure_cell`, `_AnnotationExtractor`, and `repr_context`. It also depends on low-level code object behavior and diverges for PyPy and pre-3.8 CPython.

Risks/study notes: closure-cell rewriting is delicate and interpreter-version dependent; failure degrades to `just_warn`, meaning some generated slotted class methods using bare `super()`/`__class__` may misbehave. This is one of the most runtime-sensitive attrs internals.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/_config.py`
Purpose: global switch controlling whether attrs validators execute.

Important symbols/config: module-global `_run_validators`, with `set_run_validators(run)` and `get_run_validators()`.

Dependencies/integration: referenced by generated `__init__` code, `validate()`, and `setters.validate`. The module is a shared mutable runtime flag across the vendored attrs package.

Risks/study notes: this is process-global state, so disabling validators affects all attrs classes in-process. The docstrings mark it deprecated in favor of validator APIs under the newer namespace.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/_funcs.py`
Purpose: runtime helper functions for introspection, serialization, copying/evolution, and type resolution on attrs classes.

Important symbols/config: `asdict`, `_asdict_anything`, `astuple`, `has`, `assoc`, `evolve`, and `resolve_types`. Serialization supports recursion, filtering, collection-type retention, and value serializers; `evolve` reconstructs via init aliases; `resolve_types` uses `typing.get_type_hints` and mutates frozen `Attribute.type` via `_obj_setattr`.

Dependencies/integration: depends on `_make`’s `fields`, `NOTHING`, `_obj_setattr`, and exception classes. Public API surface is re-exported from `attr.__init__` and mirrored in `_next_gen`.

Risks/study notes: `assoc` is deprecated and shallow-copies, unlike `evolve` which calls the constructor. Recursive serialization handles attrs instances nested inside collections/dicts, but `value_serializer` is invoked in different contexts (`inst, field, value` vs `None, None, value`) that callers must tolerate.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/_make.py`
Purpose: core attrs implementation. It defines field declarations, immutable `Attribute` metadata, class transformation/generation, dynamic `__init__/__repr__/__eq__/__order__/__hash__`, slots support, validators/converters composition, and `make_class`.

Important symbols/config: `attrib`, `attrs`, `Attribute`, `_CountingAttr`, `Factory`, `_ClassBuilder`, `_transform_attrs`, `_attrs_to_init_script`, `_make_method`, `_make_init`, `_make_repr`, `_make_eq`, `_make_order`, `_make_hash`, plus helper policies around `kw_only`, `on_setattr`, `cache_hash`, `auto_attribs`, `auto_detect`, `collect_by_mro`, and `match_args`. Generated methods are compiled from source strings and inserted with fake linecache entries for debugger friendliness.

Dependencies/integration: imports `_compat`, `_config`, `setters`, and exception types; almost every other attrs module builds on it. Pytest indirectly relies on it through vendored `attr.s` data classes like `WarningReport`.

Risks/study notes: this is the highest-complexity file in the subset. Key fragile areas are dynamic code generation, closure rewriting for slotted class cloning, mixed frozen/on_setattr semantics, MRO attribute collection compatibility paths, and alias handling for private names. Study `_ClassBuilder.build_class()` and `_attrs_to_init_script()` first; they explain most downstream behavior.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/_next_gen.py`
Purpose: “modern” attrs API layer (`define`, `field`, `mutable`, `frozen`) with different defaults than classic `attr.s/attr.ib`.

Important symbols/config: `define` defaults to `slots=True`, `auto_exc=True`, `auto_detect=True`, `order=False`, and mutable-class `on_setattr` convert+validate behavior. It auto-detects `auto_attribs` by first trying annotated mode and falling back on `UnannotatedAttributeError`. `field`, `asdict`, and `astuple` are streamlined wrappers.

Dependencies/integration: built directly atop `_make.attrs/attrib`, `_funcs`, and `setters`; `frozen` is a `partial(define, frozen=True, on_setattr=None)` alias. Publicly re-exported from `attr.__init__`.

Risks/study notes: inherited frozen-ness disables `on_setattr`, and explicitly requesting hooks on a subclass of a frozen base raises. The auto-attribs fallback behavior is convenient but means class shape can depend on whether annotations are complete.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/_typing_compat.pyi`
Purpose: typing-only compatibility shim for representing “an attrs instance” to type checkers.

Important symbols/config: under mypy-like environments, `AttrsInstance_` protocol requires `__attrs_attrs__`; otherwise it is an empty protocol to avoid over-constraining non-plugin type checkers.

Dependencies/integration: imported by `attr/__init__.pyi` to define the public `AttrsInstance` protocol.

Risks/study notes: this file exists purely for typing-tool behavior; runtime has no equivalent logic.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/_version_info.py`
Purpose: immutable version tuple object used for attrs’ own `__version_info__`.

Important symbols/config: `VersionInfo` is an attrs class with manual `__eq__`/`__lt__` and `functools.total_ordering`; `_from_version_string` parses `year.minor.micro[.releaselevel]`; `_ensure_tuple` allows comparison against tuples of length 1–4.

Dependencies/integration: uses `astuple`, `attrib`, and `attrs`; exported from `attr.__init__`.

Risks/study notes: comparison deliberately raises `NotImplemented` for unsupported operand shapes, then dunder methods return `NotImplemented`. Releaselevel ordering is lexical, with a comment assuming strings like `"dev0" < "final" < "post1"`.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/_version_info.pyi`
Purpose: stub for `VersionInfo`.

Important symbols/config: exposes read-only typed properties `year`, `minor`, `micro`, and `releaselevel`.

Dependencies/integration: supports typed access to `attr.__version_info__`.

Risks/study notes: the stub omits comparison methods and constructor details, so it is intentionally incomplete relative to runtime behavior.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/converters.py`
Purpose: bundled converter helpers for attrs fields.

Important symbols/config: `optional` wraps a converter to pass through `None` and preserve optional annotations; `default_if_none` substitutes a literal default or zero-arg factory, with explicit validation around mutually exclusive/default-less cases; `to_bool` normalizes common truthy/falsy values.

Dependencies/integration: depends on `_AnnotationExtractor` for propagated annotations and `Factory`/`NOTHING`/`pipe` from attrs internals. Publicly re-exported from `attr.__init__`.

Risks/study notes: `default_if_none` forbids `Factory(..., takes_self=True)` because converter context lacks `self`. `to_bool` uses set membership, so non-hashable inputs fall through to `ValueError`.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/converters.pyi`
Purpose: typing stub for bundled converters.

Important symbols/config: exposes `pipe`, `optional`, overloaded `default_if_none`, and `to_bool`.

Dependencies/integration: references public `_ConverterType` from the main stub package.

Risks/study notes: type precision is intentionally loose for converter composition; `to_bool` is annotated only for `str` input even though runtime accepts booleans and ints too.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/exceptions.py`
Purpose: attrs-specific exception taxonomy.

Important symbols/config: immutable/frozen errors (`FrozenError`, `FrozenInstanceError`, `FrozenAttributeError`), structural misuse errors (`NotAnAttrsClassError`, `AttrsAttributeNotFoundError`, `UnannotatedAttributeError`, `DefaultAlreadySetError`, `PythonTooOldError`), and `NotCallableError`.

Dependencies/integration: raised across `_make`, `_funcs`, and `setters`. `FrozenError` mirrors `namedtuple`’s `AttributeError`-style semantics.

Risks/study notes: `NotCallableError.__init__` uses `super(TypeError, self).__init__(...)`, which is unusual and worth scrutiny; it still stores `msg`/`value` manually and overrides `__str__`.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/exceptions.pyi`
Purpose: stubs for attrs exception classes.

Important symbols/config: declares class hierarchy and typed fields for `FrozenError` and `NotCallableError`.

Dependencies/integration: complements runtime exception types for type checkers.

Risks/study notes: purely declarative; behavior nuances like `args` contents or custom `__str__` are not modeled.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/filters.py`
Purpose: prebuilt filter predicates for `attr.asdict`.

Important symbols/config: `_split_what` separates type objects from `Attribute` instances; `include(*what)` and `exclude(*what)` return closures checking value class membership and/or exact attribute identity.

Dependencies/integration: depends on `Attribute` from `_make` and is re-exported publicly.

Risks/study notes: filtering by class is exact `value.__class__ in cls`, not `isinstance`, so subclasses are excluded unless explicitly listed.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/filters.pyi`
Purpose: typing stub for `include`/`exclude` filters.

Important symbols/config: both functions accept unions of `type` and `Attribute[Any]` and return `_FilterType[Any]`.

Dependencies/integration: supports typing for `attr.asdict(..., filter=...)`.

Risks/study notes: straightforward stub; runtime exact-class semantics are not visible here.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/setters.py`
Purpose: built-in `on_setattr` hooks for attrs classes.

Important symbols/config: `pipe` composes setter hooks; `frozen` always raises `FrozenAttributeError`; `validate` reruns per-attribute validators unless globally disabled; `convert` reruns converters; `NO_OP` disables inherited/class-wide hooks for specific fields.

Dependencies/integration: consumed heavily by `_make.py` and `_next_gen.py` when generating `__setattr__` and choosing defaults like `_ng_default_on_setattr`.

Risks/study notes: hooks run on normal attribute assignment after initialization, so mutable attrs classes can enforce conversions/validation at mutation time. Since this is driven by generated `__setattr__`, custom user `__setattr__` is incompatible with attrs hooks.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/setters.pyi`
Purpose: typing stub for setter hooks and `NO_OP`.

Important symbols/config: typed signatures for `frozen`, `pipe`, `validate`, `convert`, plus `_NoOpType` and `NO_OP`.

Dependencies/integration: referenced from the main attrs stub to model `on_setattr` parameters.

Risks/study notes: `convert` deliberately returns `Any` to allow heterogeneous pipelines; otherwise this is a thin mirror of runtime APIs.
