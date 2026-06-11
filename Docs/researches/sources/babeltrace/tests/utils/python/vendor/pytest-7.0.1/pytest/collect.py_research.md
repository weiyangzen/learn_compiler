# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/pytest/collect.py

Source group: `group-000055-6a27cfb067e7`
Grouped report: `Docs/researches/groups/group-000055-6a27cfb067e7_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/pytest/collect.py`
- Purpose: compatibility shim for deprecated `pytest.collect` imports.
- Important symbols: `COLLECT_FAKEMODULE_ATTRIBUTES` defines the allowed legacy names; `FakeCollectModule` proxies attribute access to top-level `pytest` while warning with `PYTEST_COLLECT_MODULE`; the module replaces `sys.modules["pytest.collect"]`.
- Dependencies: `pytest`, `_pytest.deprecated.PYTEST_COLLECT_MODULE`, `warnings`, and `ModuleType`.
- Integration role: preserves old import paths without maintaining a real submodule.
- Risks/study notes: this is global `sys.modules` monkeypatching, so import order matters; only names in `COLLECT_FAKEMODULE_ATTRIBUTES` are supported, and each access emits a deprecation warning.
