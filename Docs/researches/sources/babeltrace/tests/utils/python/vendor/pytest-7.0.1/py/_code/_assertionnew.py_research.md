# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_code/_assertionnew.py

Source group: `group-000052-1884c4d185b7`
Grouped report: `Docs/researches/groups/group-000052-1884c4d185b7_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_code/_assertionnew.py`
- Purpose/integration: AST-based assertion reinterpretation engine used to rebuild failed `assert` expressions with intermediate values for better error messages.
- Key points: `interpret`, `run`, and `getfailure` drive the process; `DebugInterpreter` subclasses `ast.NodeVisitor` and implements evaluators for names, comparisons, boolean/unary/binary ops, calls, attributes, assignments, and asserts. Depends on `ast`, `py.code.Frame`, and `_format_explanation`. Risks/study notes: it re-executes pieces of user expressions in the target frame, which can duplicate side effects, and `visit_Call` references older AST fields like `starargs`/`kwargs`, so interpreter-version compatibility is a key area to inspect.
