# Research: sources/distcc/include_server/parse_file_test.py

## Purpose
This unittest module verifies the directive parser’s regexes and its ability to extract include directives and macro definitions from fixture files.

## Important APIs/Data Structures
- `parse_file_Test`
- Direct test targets:
  - `POUND_SIGN_RE`
  - `MACRO_EXPR_RE`
  - `DIRECTIVE_RE`
  - `BACKSLASH_RE`
  - `PAIRED_COMMENT_RE`
  - `COMMENT_RE`
  - `INCLUDE_STRING_RE`
  - `ParseFile.Parse(...)`

## Control Flow
`setUp()` builds an `IncludeAnalyzer` mostly to satisfy surrounding module expectations, though the actual parser tests instantiate their own `ParseFile`. The tests then:
1. Assert regex behavior on representative directive and comment strings.
2. Parse `test_data/more_macros.c` and verify the returned computed-include expressions and inserted macro definitions.
3. Parse `test_data/computed_includes.c` on top of the same symbol table and verify both computed-include expressions and macro table updates.

## Dependencies
- Local modules: `basics`, `cache_basics`, `parse_file`, `include_server`, `include_analyzer`
- Stdlib: `unittest`

## Integration Points
- The fixture-driven tests mirror the production relationship where parsed macros later feed `macro_eval.ResolveExpr()`.
- The module indirectly validates that parser output shape matches analyzer expectations: `(quote_includes, angle_includes, expr_includes, next_includes)`.

## Risks
- The setup touches `include_server` globals that do not appear central to the parser assertions, which suggests some legacy coupling.
- Coverage is narrow around computed includes and macro parsing; complex `#include_next` cases are not exercised here.

## Test/Build Signals
- Direct regression signal for parser tokenization and directive recognition.
- Provides the clearest ground truth for how fixture files under `test_data` should populate the symbol table.
