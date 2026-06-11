# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/python.py

Source group: `group-000050-5782a3e8f87c`
Grouped report: `Docs/researches/groups/group-000050-5782a3e8f87c_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/python.py`
- Purpose: core Python test discovery, xunit-style setup bridging, parametrization expansion, fixture-aware function item construction, and execution entrypoints for plain Python tests.
- Important symbols/configuration: ini keys `python_files`, `python_classes`, `python_functions`, and the long escape-disable flag control discovery and parametrized ID escaping; `pytest_collect_file`, `pytest_pycollect_makemodule`, and `pytest_pycollect_makeitem` build `Module`, `Package`, `Class`, and `Function`; `PyCollector.collect` walks `__dict__`/MRO in definition order while skipping `IGNORED_ATTRIBUTES`; `Metafunc.parametrize`, `CallSpec2`, `_find_parametrized_scope`, and `idmaker` drive collection-time cartesian expansion; `pytest_pyfunc_call` executes sync tests and skips unsupported async returns/functions.
- Dependencies/configuration: tightly bound to fixture manager internals, mark structures, node hierarchy, path import helpers, scope enum, traceback formatting, and collection hooks; imports test modules with configurable `--import-mode`.
- Integration role: this is one of pytest’s main execution backbones, turning Python files and objects into runnable `Item`s while reconciling fixtures, marks, parametrization, class/module/package setup, and reporting metadata.
- Risks: collection uses live attribute access and module import side effects; old-style xunit functions are wrapped via injected hidden fixtures, so fixture parsing order matters; string-based parameter IDs and escape settings directly affect nodeid stability; `Class.newinstance()` assumes zero-arg construction and explicitly rejects custom `__init__`/`__new__`; async support is intentionally delegated to plugins and otherwise skipped with warnings.
- Study notes: the key flow is `pytest_collect_file` -> `Module.collect`/`Class.collect` -> `PyCollector._genfunctions` -> `Function`; for parametrization, read `Metafunc.parametrize` alongside `CallSpec2.setmulti` and `idmaker`; for legacy behavior, note the xunit fixture injection helpers and `InstanceDummy` compatibility shim.
