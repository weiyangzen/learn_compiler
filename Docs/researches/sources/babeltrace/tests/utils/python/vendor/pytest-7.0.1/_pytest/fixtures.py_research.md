# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/fixtures.py

Source group: `group-000048-bd8dcb2637c8`
Grouped report: `Docs/researches/groups/group-000048-bd8dcb2637c8_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/fixtures.py`
Purpose: core fixture system implementation: discovery, scoping, parametrization, dependency closure, request objects, execution, teardown, and lookup errors.

- Important symbols: `FixtureManager` indexes fixture defs and computes closures; `FixtureDef` stores one fixture factory plus scope/params/cache/finalizers; `FixtureRequest` and `SubRequest` resolve and execute fixtures dynamically; `FuncFixtureInfo` captures direct and transitive fixture requirements; `fixture()` / `FixtureFunctionMarker` implement the decorator; `pytest_fixture_setup()` is the main execution hook.
- Scoping/caching: `Scope`-based lookup via `get_scope_node()`/`get_scope_package()`; `FixtureDef.cached_result` caches either value or exception triple keyed by param identity/index; finalizers are chained so dependent fixtures tear down in reverse dependency order.
- Parametrization/integration: `pytest_generate_tests()` turns parametrized fixtures into indirect parametrization; `add_funcarg_pseudo_fixture_def()` synthesizes fixture defs for direct funcargs; `reorder_items()` groups tests to minimize high-scope fixture churn.
- Dependencies/integration: relies on `_pytest.compat` for arg introspection and unwrapping, `_pytest.mark.ParameterSet`, `_pytest.scope.Scope`, `_pytest.nodes`, session setup state, and plugin hook `pytest_fixture_post_finalizer`.
- Risks: scope mismatch detection is runtime and failure messages depend on call-stack inspection; `execute()` compares cache keys by identity, intentionally avoiding expensive/equality-sensitive `==`; fixture functions yielding more than once hard-fail during teardown.
- Study notes: fixture definitions from plugins without a location are inserted before conftest fixtures, but after other locationless fixtures; autouse fixtures are tracked by nodeid ancestry, not by filesystem traversal alone.
