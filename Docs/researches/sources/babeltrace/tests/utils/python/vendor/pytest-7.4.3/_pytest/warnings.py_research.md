# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/warnings.py

Source group: `group-000060-30952c636f68`
Grouped report: `Docs/researches/groups/group-000060-30952c636f68_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/warnings.py`
- Purpose: global warning capture/filtering plugin integrated with pytest hooks.
- Important symbols: marker registration for `filterwarnings`, context manager `catch_warnings_for_item()`, `warning_record_to_str()`, hookwrappers for collection/runtest/sessionfinish/terminal summary/initial conftest loading.
- Dependencies: `apply_warning_filters`, `parse_warning_filter`, `Config`, `Session`, `Item`, `TerminalReporter`, stdlib `warnings`.
- Integration role: central place where warnings are captured and forwarded through `pytest_warning_recorded.call_historic`, enabling terminal summaries and plugin consumers.
- Risks: filters combine ini, CLI, and per-item markers, so precedence details matter; warnings produced during summary/sessionfinish are also captured, which can create late-stage reports.
- Study notes: if interpreter warning options are unset, deprecation warnings are forced visible by default; `warning_record_to_str()` optionally augments resource warnings with `tracemalloc` allocation traces.
