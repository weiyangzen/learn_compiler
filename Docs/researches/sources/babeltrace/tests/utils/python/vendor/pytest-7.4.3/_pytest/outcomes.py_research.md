# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/outcomes.py

Source group: `group-000059-f2c6cbcf4de4`
Grouped report: `Docs/researches/groups/group-000059-f2c6cbcf4de4_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/outcomes.py`
- Purpose: defines pytest’s control-flow exceptions and public helpers for skip/fail/xfail/exit/import-or-skip behavior.
- Key symbols/config: `OutcomeException` (inherits `BaseException`), subclasses `Skipped`, `Failed`, `Exit`, `XFailed`, decorator `_with_exception` attaching `.Exception` to helper callables, and helpers `exit/skip/fail/xfail/importorskip`.
- Dependencies/integration: used broadly across collection and runtime; deprecation flow for `msg=` comes from `KEYWORD_MSG_ARG`; `importorskip` checks versions via `packaging.version.Version`.
- Risks/study notes: `OutcomeException` being a `BaseException` avoids accidental swallowing by ordinary `except Exception`; `skip(..., allow_module_level=True)` is the only supported module-level collection skip path; deprecated `msg` and modern `reason` cannot be passed together.
