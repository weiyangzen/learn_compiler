# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/python.py

Source group: `group-000059-f2c6cbcf4de4`
Grouped report: `Docs/researches/groups/group-000059-f2c6cbcf4de4_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/python.py`
- Purpose: main Python-specific collection and execution layer: discovers Python tests, imports test modules, bridges xUnit/nose-style setup, runs test callables, and implements parametrization machinery.
- Key symbols/config: CLI/ini config `python_files`, `python_classes`, `python_functions`, `disable_test_id_escaping_and_forfeit_all_rights_to_community_support`, hooks `pytest_collect_file`, `pytest_pycollect_makeitem`, `pytest_pyfunc_call`, `pytest_generate_tests`, node types `PyCollector`, `Module`, `Package`, `Class`, `Function`, `FunctionDefinition`, and parametrization types `IdMaker`, `CallSpec2`, `Metafunc`.
- Dependencies/integration: builds on `_pytest.nodes`, fixtures, markers from `_pytest.mark.structures`, import helpers from `_pytest.pathlib`, skip/fail outcomes, scope resolution, and config hooks; this is the layer that turns filesystem nodes into runnable Python `Item`s.
- Risks/study notes: async test functions are not run here and are skipped with warnings unless an async plugin intercepts; xUnit and nose compatibility is implemented by injecting hidden autouse fixtures or finalizers, which is subtle but important; collection rejects classes with custom `__init__`/`__new__`, warns on non-function objects and yield tests, and parametrization strictly validates argument names, indirect scope, and ID generation/uniqueness.
