# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/tomli/__init__.py

Source group: `group-000055-6a27cfb067e7`
Grouped report: `Docs/researches/groups/group-000055-6a27cfb067e7_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/tomli/__init__.py`
- Purpose: top-level `tomli` API surface for TOML parsing.
- Important symbols: exports `loads`, `load`, and `TOMLDecodeError`; defines `__version__ = "1.2.3"`; rewrites `TOMLDecodeError.__module__` to `"tomli"` for cleaner public exception identity.
- Dependencies: imports implementations from `tomli._parser`.
- Integration role: stable user-facing facade for the bundled TOML parser used by vendored pytest dependencies.
- Risks/study notes: intentionally tiny wrapper; all parsing behavior and errors live in `_parser.py`.
