# Research: sources/flex/tests/cxx_yywrap.ll

## Purpose
This scanner tests custom `yywrap()` behavior in the C++ backend by chaining multiple input files at EOF. It demonstrates that a generated lexer can swap its input stream from inside `yywrap()`.

## Important APIs / Data Structures
Key elements are the generated class `testFlexLexer`, the overridden method `int testFlexLexer::yywrap()`, `switch_streams`, and the global file list `files[MAX_FILES]` with `filecounter`.

## Control Flow
The scanning rule ignores every character. `main` collects up to ten filenames, increments `filecounter`, constructs a lexer, manually calls `yywrap()` once to prime the first file, then runs `yylex()`. Each later EOF triggers `yywrap()`, which opens the next file in reverse order, switches streams to a new `ifstream`, prints a progress line, and returns `0` until the list is exhausted, after which it returns `1`.

## Dependencies
The file includes `config.h` and `<fstream>`, and depends on flex C++ code generation with overridable `yywrap()`.

## Integration Points
It integrates EOF handling, dynamic stream replacement, and argument-driven test setup. The companion fixture files provide the content to be chained through the lexer.

## Risks
The code leaks the allocated `ifstream` objects and never deletes the lexer instance. That is acceptable for a short-lived test but weak for memory hygiene. File order is reverse of argument order because `filecounter` is decremented before use.

## Test / Build Signals
The main signals are successful compilation of the override, visible `NOW WRAPPING TO READ ...` messages during file transitions, and final `TEST RETURNING OK.` after all files are consumed.
