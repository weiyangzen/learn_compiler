# Research: sources/flex/tests/cxx_restart.ll

## Purpose
This file tests that the generated C++ lexer exposes and tolerates `yyrestart(NULL)` after a normal scan. The lexer itself is trivial; the API surface is the point of the test.

## Important APIs / Data Structures
Important APIs are `yyFlexLexer`, `switch_streams`, `yylex`, and `yyrestart(NULL)`.

## Control Flow
The only rule ignores every matched character. `main` constructs a `yyFlexLexer`, scans stdin to EOF, calls `yyrestart(NULL)`, then prints the standard OK message.

## Dependencies
It depends on flex C++ generation, `config.h`, and the generated scanner class definition.

## Integration Points
This test integrates runtime scanner execution with a post-scan restart call, validating that the generated C++ wrapper exposes restart semantics comparable to the C API.

## Risks
The test does not resume scanning after restart, so it only proves the call is accepted without crashing. It does not check buffer replacement or stream rebinding after restart.

## Test / Build Signals
Build success confirms the method exists on the generated class. Runtime success is a no-crash `yyrestart(NULL)` followed by `TEST RETURNING OK.` when using `cxx_restart.txt` or equivalent input.
