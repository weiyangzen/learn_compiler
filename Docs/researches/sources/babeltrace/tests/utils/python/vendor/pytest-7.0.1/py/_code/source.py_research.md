# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_code/source.py

Source group: `group-000053-75170ac6bbb1`
Grouped report: `Docs/researches/groups/group-000053-75170ac6bbb1_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_code/source.py`
Purpose: immutable source-fragment model plus helpers for extracting, deindenting, compiling, and mapping source statements.

Important symbols/configuration: `Source`, `compile_`, `getfslineno`, `findsource`, `getsource`, `deindent`, `getstatementrange_ast`, and legacy `getstatementrange_old`. `Source.compile` synthesizes pseudo-filenames and populates `linecache` so generated code retains traceback/source lookup support.

Dependencies/integration: uses `inspect`, `tokenize`, optional `_ast`, and `py.code.Code/getrawcode`. `getstatementrange_ast` feeds traceback display logic from `_code/code.py`.

Risks/study notes: AST path falls back to older parsing on `ValueError`; deindent logic tokenizes to avoid corrupting multiline literals but may still be lossy on malformed input; line numbers are 0-based internally; compile-time `SyntaxError` is rewrapped with reconstructed context, which changes exception surface.
