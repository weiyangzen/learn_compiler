# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/mark/expression.py

Source group: `group-000059-f2c6cbcf4de4`
Grouped report: `Docs/researches/groups/group-000059-f2c6cbcf4de4_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/mark/expression.py`
- Purpose: parses and evaluates the boolean mini-language used by pytest `-k`/`-m` matching; empty input compiles to `False`, with precedence `not` > `and` > `or`.
- Key symbols/config: `TokenType`/`Token`, `ParseError` with 1-based column reporting, `Scanner.lex/accept/reject`, recursive-descent functions `expression/expr/and_expr/not_expr`, `IDENT_PREFIX="$"` to avoid Python keyword/name collisions, `Expression.compile/evaluate`.
- Dependencies/integration: builds a restricted Python `ast.Expression`, compiles it with `compile(..., mode="eval")`, and evaluates against `MatcherAdapter`, which turns identifier lookups back into `matcher(str)`.
- Risks/study notes: safety relies on the lexer/parser only emitting boolean AST nodes plus `ast.Name`, and `eval` runs with empty `__builtins__`; identifiers matching `or/and/not` are reserved as operators, and `MatcherAdapter.__iter__/__len__` are intentionally unimplemented because lookup is key-driven.
