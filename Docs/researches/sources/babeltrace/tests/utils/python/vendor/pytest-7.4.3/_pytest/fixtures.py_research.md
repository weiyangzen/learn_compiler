# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/fixtures.py

Source group: `group-000058-055c27ac9814`
Grouped report: `Docs/researches/groups/group-000058-055c27ac9814_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/fixtures.py`
- Purpose: core fixture system implementation: fixture discovery, visibility, dependency closure, parametrization, request/subrequest objects, setup, caching, teardown, and fixture-related error reporting.
- Important symbols/config:
  - `FixtureDef` stores fixture metadata, params/ids, scope, cache, and finalizers.
  - `FixtureRequest` / `SubRequest` provide runtime access to fixture values, node context, scope checking, and finalizer scheduling.
  - `FixtureManager` owns discovery maps (`_arg2fixturedefs`, `_nodeid_autousenames`) and collection-time closure computation.
  - `fixture()` and `FixtureFunctionMarker` implement the public decorator API; `yield_fixture()` is deprecated wrapper.
  - `pytest_addoption()` registers `usefixtures` ini.
- Dependencies/integration:
  - `pytest_sessionstart()` installs `FixtureManager` onto the session.
  - Collection uses `FixtureManager.getfixtureinfo()` and `getfixtureclosure()` to compute per-item fixture requirements.
  - Runtime setup delegates through hook `pytest_fixture_setup`; default implementation is in this file.
  - Parametrization integrates with `Metafunc` through `pytest_generate_tests()`.
- Notable implementation details:
  - Direct parametrization is normalized into synthetic `FixtureDef`s by `add_funcarg_pseudo_fixture_def()`.
  - `reorder_items()` groups parametrized tests by high-scope fixture keys to reduce expensive setup/teardown churn.
  - `FixtureDef.execute()` caches by `cache_key()` and tears down prior parametrized instances before recreating them.
  - Generator fixtures are supported by `call_fixture_func()` + `_teardown_yield_fixture()`; extra yields are hard errors.
  - `parsefactories()` discovers decorated fixtures on modules/plugins/classes, preserving precedence based on location and node visibility.
- Risks:
  - Many behaviors rely on private attributes attached to items (`_fixtureinfo`, `funcargs`, `callspec`, `nofuncargs`), so internal invariants are tight.
  - `FixtureDef.cache_key()` uses object identity/equality semantics indirectly; unusual parameter objects can affect reuse behavior.
  - Scope mismatch checking is strict and can fail late when dynamic `getfixturevalue()` is used.
  - Finalizer exception handling only surfaces the first teardown failure.
- Study notes:
  - Good reading path: decorator API (`fixture`) -> discovery (`parsefactories`) -> request resolution (`_getnextfixturedef`, `_compute_fixture_value`) -> execution (`pytest_fixture_setup`, `call_fixture_func`) -> teardown (`finish`).
  - `FixtureLookupError.formatrepr()` is the main user-facing diagnostic path for missing/recursive fixtures.
