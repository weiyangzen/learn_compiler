# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/tomli/__init__.py

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/tomli/__init__.py`
- Purpose: top-level API for vendored `tomli`.
- Important symbols/deps: re-exports `loads`, `load`, and `TOMLDecodeError` from `._parser`; fixes `TOMLDecodeError.__module__` so the exception appears to come from `tomli`.
- Integration/risk/study: version is pinned at `2.0.1`; consumers should treat this as a stable parser facade while implementation details stay in private modules.
