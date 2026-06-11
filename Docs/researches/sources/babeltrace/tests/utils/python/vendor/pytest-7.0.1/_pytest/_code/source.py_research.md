# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/_code/source.py

Source group: `group-000047-42aa2ec539a4`
Grouped report: `Docs/researches/groups/group-000047-42aa2ec539a4_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/_code/source.py`
- Purpose: immutable source-fragment wrapper plus helpers for finding source, deindenting it, and computing statement ranges from AST/token boundaries.
- Important symbols: `Source`, `findsource()`, `getrawcode()`, `deindent()`, `get_statement_startend2()`, `getstatementrange_ast()`.
- Dependencies/integration: uses `inspect`, `ast`, `tokenize`, `textwrap`, `warnings`; consumed by traceback rendering to show the active statement rather than entire files.
- Risks/study notes: statement-boundary logic is heuristic and compensates for AST limitations with `inspect.BlockFinder`; decorated defs/classes and trailing comments/blank lines are explicitly handled.
