# Research: sources/babeltrace/tests/conftest.py

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/conftest.py`
- Purpose: central pytest configuration for Babeltrace tests, including environment/bootstrap logic, reusable fixtures, plugin availability gating, and dynamic Catch2 test collection.
- Key symbols/config: `_set_config_build_root_tests_dirs()` derives build paths from `BT_TESTS_BUILDDIR`; session/configure hooks attach `build_root_dir`, `build_tests_dir`, `ctf_traces_dir`; many session fixtures expose discovered bt2 component classes. `_Catch2TestFile` maps `test-*.cpp` sources to built test binaries, lists Catch2 tests with `--list-tests`, and creates `_Catch2TestItem`s that run a single test case.
- Dependencies/integration/risks: depends on `pytest`, `bt2`, `bt_tests_utils`, and environment setup from `tests/utils/env.sh`. This file is the bridge between Python pytest and compiled Catch2 binaries; failures here can suppress large swaths of the suite.
