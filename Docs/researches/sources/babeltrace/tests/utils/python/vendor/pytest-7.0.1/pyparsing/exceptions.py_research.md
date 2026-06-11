# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/pyparsing/exceptions.py

Source group: `group-000055-6a27cfb067e7`
Grouped report: `Docs/researches/groups/group-000055-6a27cfb067e7_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/pyparsing/exceptions.py`
- Purpose: defines pyparsing runtime exceptions and their formatting/introspection behavior.
- Important symbols: `ParseBaseException` stores `loc`, `msg`, input text, and optional parser element; properties `line`, `lineno`, `col`/`column` derive human-readable locations; `explain_exception()` walks traceback frames to show parser stack context.
- Dependencies: uses `util.col`, `util.line`, `util.lineno`, `_collapse_string_to_ranges`, and Unicode classes from `unicode.py` to build `_exception_word_extractor` for readable “found …” snippets.
- Integration role: central error surface for parser failures, fatal parse stops, syntax-stop behavior, and recursive grammar validation failures.
- Risks/study notes: `__str__` includes dynamic extraction of nearby text, so very malformed inputs still route through regex matching; `mark_input_line()` strips the line after inserting the marker, which can hide leading/trailing whitespace context; traceback explanation depends on frame names like `parseImpl` and `_parseNoCache`, so internal refactors could reduce diagnostic quality.
