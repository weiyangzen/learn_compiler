# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/reports.py

Source group: `group-000050-5782a3e8f87c`
Grouped report: `Docs/researches/groups/group-000050-5782a3e8f87c_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/reports.py`
- Purpose: report model layer for collection and test execution, including terminal rendering, captured-output accessors, and JSON-like serialization/deserialization.
- Important symbols: `BaseReport` common API (`toterminal`, `longreprtext`, `caplog`, `capstdout`, `capstderr`, outcome helpers); `TestReport.from_item_and_call` converts runtime call state into user-visible outcomes/longrepr; `CollectReport` models collection-phase results; `_report_to_json` and `_report_kwargs_from_json` serialize rich traceback structures; `pytest_report_to_serializable`/`pytest_report_from_serializable` expose hook-level conversion.
- Dependencies/configuration: coupled to `_pytest._code` repr classes, `TerminalWriter`, node/report conventions, and `skip.Exception` semantics from runtest/collection.
- Integration role: shared data contract among runner, terminal reporting, plugins, and distributed/serialized reporting paths.
- Risks: serialization is marked experimental and only handles known repr entry types; collection results are deliberately dropped to `None` during JSON conversion; dynamic `extra` attributes mean plugin extensions can vary shape; terminal rendering relies on duck-typed `toterminal`.
- Study notes: `TestReport.from_item_and_call` is the key mapping from call outcome to `passed/failed/skipped`; follow `longrepr` handling for skip, setup/teardown failure, and rich exception reprs; xdist-style serialization logic lives here.
