# Research: sources/flex/tests/cxx_basic.ll

## Purpose
This scanner is the minimal C++ backend smoke test. It verifies that flex can generate a `yyFlexLexer` subclass that compiles, reads from C++ iostreams, and runs to completion.

## Important APIs / Data Structures
Important APIs are the generated `yyFlexLexer` class, `switch_streams(&std::cin, &std::cout)`, and `yylex()`. There are no custom data structures beyond the scanner object itself.

## Control Flow
The scanner defines one catch-all rule that ignores every matched character. `main` constructs a `yyFlexLexer`, connects it to standard streams, runs `yylex()` until EOF, then prints `TEST RETURNING OK.`.

## Dependencies
The file includes `config.h` and relies on flex C++ code generation from `%option c++`. It also depends on the generated scanner class being linked with the C++ standard library.

## Integration Points
This test sits at the boundary between flex code generation and the C++ runtime API. It pairs naturally with `cxx_basic.txt`, whose content is irrelevant beyond providing some input to consume.

## Risks
Behavioral coverage is intentionally minimal: it does not inspect tokens, override virtual hooks, or exercise multiple scanner objects. It mostly proves buildability and baseline execution.

## Test / Build Signals
The primary signals are successful C++ compilation, successful runtime consumption of stdin, and the final `TEST RETURNING OK.` line. Any failure usually points to broken C++ backend generation or iostream integration.
