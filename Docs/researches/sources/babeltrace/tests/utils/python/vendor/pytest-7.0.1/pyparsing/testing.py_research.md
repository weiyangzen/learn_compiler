# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/pyparsing/testing.py

Source group: `group-000055-6a27cfb067e7`
Grouped report: `Docs/researches/groups/group-000055-6a27cfb067e7_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/pyparsing/testing.py`
- Purpose: testing utilities for pyparsing itself and consumers writing parser unit tests.
- Important symbols: `pyparsing_test.reset_pyparsing_context` snapshots/restores global parser configuration; `TestParseResultsAsserts` adds assertion helpers for parse lists, dicts, `runTests()` output, and parse exceptions; `with_line_numbers()` formats diagnostic line/column guides.
- Dependencies: uses `ParserElement`, `ParseException`, `Keyword`, `__diag__`, and `__compat__` from `.core`, plus `re` and `contextmanager`.
- Integration role: isolates global parser state in tests and standardizes assertions around `ParseResults`.
- Risks/study notes: `restore()` appears to assign `__compat__.collect_all_And_tokens` to the whole saved dict instead of the saved boolean field, which looks like a real restoration bug; the context manager manipulates class-global parser settings, so concurrent test execution would be unsafe without process isolation.
