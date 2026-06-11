# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/_io/terminalwriter.py

Source group: `group-000047-42aa2ec539a4`
Grouped report: `Docs/researches/groups/group-000047-42aa2ec539a4_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/_io/terminalwriter.py`
- Purpose: terminal/file output helper with width handling, ANSI markup, and optional Python syntax highlighting.
- Important symbols: `get_terminal_width()`, `should_do_markup()`, `TerminalWriter` methods `markup`, `sep`, `write`, `line`, `_write_source`, `_highlight`.
- Dependencies/integration: uses vendored `wcwidth`, optional `colorama` on Windows, optional `pygments` for code highlighting, and `_pytest.config.exceptions.UsageError` for invalid theme env vars.
- Risks/study notes: color behavior is driven by `PY_COLORS`, `NO_COLOR`, `FORCE_COLOR`, `TERM`; Unicode write failures are escaped to ASCII instead of surfacing; highlighting is best-effort and disabled when markup is unavailable.
