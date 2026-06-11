# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/compat.py

Source group: `group-000048-bd8dcb2637c8`
Grouped report: `Docs/researches/groups/group-000048-bd8dcb2637c8_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/compat.py`
Purpose: version/behavior compatibility helpers used across pytest internals, especially introspection, safe attribute access, typing shims, and legacy path bridging.

- Important symbols: `LEGACY_PATH`/`legacy_path()` bridge `py.path.local`; `NOTSET` singleton is a typed sentinel; `getfuncargnames()` computes mandatory fixture/test args; `get_real_func()`/`get_real_method()` unwrap decorators while respecting pytest’s own wrapper boundary; `ascii_escaped()` normalizes bytes/unicode for display; `safe_getattr()` and `safe_isclass()` guard against hostile objects.
- Version shims: imports `importlib.metadata` conditionally; backports `nullcontext`, `final`, and `cached_property` for older Python.
- Dependencies/integration: relies on `inspect.signature`, `attr`, `py`, and `_pytest.outcomes.fail`; heavily used by fixture discovery, hook path compat, and reporting code.
- Risks: `get_real_func()` limits unwrapping to 100 layers and raises on cycles; argument introspection can fail for exotic callables and converts that into pytest failure.
- Study notes: `getfuncargnames()` deliberately strips mock-injected parameters and pseudo-bound method `self`/`cls`, which is central to fixture resolution correctness.
