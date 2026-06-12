# Research: sources/distcc/include_server/parse_file.py

## Purpose
This module is a fast directives-only parser for C/C++ source files. It scans for `#include`, `#include_next`, `#import`, and `#define` lines, extracting direct includes and macro definitions without attempting full parsing of the language.

## Important APIs/Data Structures
- Regexes:
  - `RE_INCLUDE_DEFINE`
  - `POUND_SIGN_RE`
  - `MACRO_EXPR_RE`
  - `DIRECTIVE_RE`
  - `INCLUDE_STRING_RE`
  - `BACKSLASH_RE`
  - `COMMENT_RE`
  - `PAIRED_COMMENT_RE`
- `InsertMacroDefInTable(lhs, rhs, symbol_table, callback_function)`
- `ParseFile`:
  - `SetDefineCallback(callback_function)`
  - `_ParseFine(...)`
  - `Parse(filepath, symbol_table)`

## Control Flow
`Parse()`:
1. Reads the file as `latin-1`.
2. Scans coarsely for any appearance of `include`, `define`, or `import`.
3. For each candidate line, backs up to the line start and avoids reprocessing the same line.
4. Uses `POUND_SIGN_RE` to detect a directive line.
5. Passes matched directive slices to `_ParseFine()`, which strips paired comments and backslash-newline continuations, then parses with `DIRECTIVE_RE`.
6. Records:
   - quoted include paths,
   - angle include paths,
   - computed include expressions,
   - `include_next` paths,
   - macro definitions inserted into `symbol_table`.
7. Calls the define callback whenever a macro definition is inserted, allowing higher layers to invalidate memoized computed-include support.

## Dependencies
- Local modules: `basics`, `cache_basics`, `statistics`
- Stdlib: `re`, `time`

## Integration Points
- `include_analyzer_memoizing_node.py` is the primary consumer, using parsed include lists and the evolving symbol table during graph construction.
- `macro_eval.py` reuses `INCLUDE_STRING_RE` to recognize include-like macro-expansion results.
- The define callback is connected to `SupportMaster.InvalidateRecords()` in the memoizing analyzer.

## Risks
- The parser is intentionally incomplete: it ignores most directives, does not fully handle pathological line-continuation cases, and only recognizes a restricted macro-expression grammar.
- `include_next` with computed expressions is marked unsupported.
- Because it is directives-only, correctness depends on false positives being benign and false negatives being rare in real header style.

## Test/Build Signals
- `parse_file_test.py` directly validates the key regexes, macro-definition insertion behavior, and parsing of fixture files containing computed includes and macros.
- `include_analyzer_test.py` provides larger integration coverage showing that parser outputs lead to correct include closure results.
