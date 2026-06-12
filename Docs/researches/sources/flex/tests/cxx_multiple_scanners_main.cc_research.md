# Research: sources/flex/tests/cxx_multiple_scanners_main.cc

## Purpose
This main program is the integration harness for two generated C++ lexer classes. It proves that the program can include `FlexLexer.h` twice under different `yyFlexLexer` aliases and run both scanners interleaved.

## Important APIs / Data Structures
Important interfaces are the macro redefinitions of `yyFlexLexer`, the generated classes `S1_FlexLexer` and `S2_FlexLexer`, and each object’s `yylex()` method. The main data structures are two heap-allocated scanner instances and two integer liveness flags.

## Control Flow
The file first aliases `yyFlexLexer` to `S1_FlexLexer`, includes `FlexLexer.h`, then repeats that pattern for `S2_FlexLexer`. In `main`, it creates one instance of each class and alternates calls to `S1->yylex()` and `S2->yylex()` until both return `0`, then prints `TEST RETURNING OK.` and deletes both objects.

## Dependencies
It depends on both generated scanner translation units and on `FlexLexer.h` supporting repeated inclusion with macro aliasing.

## Integration Points
This is the central coexistence test for the two C++ scanners. It validates separate object state, separate EOF progression, and compatible generated class names.

## Risks
No explicit assertions check returned token values, so some semantic mismatches could go unnoticed if the scanners merely terminate. The harness also assumes concurrent interleaving is enough to expose symbol collisions or shared static-state bugs.

## Test / Build Signals
The main signals are successful double inclusion of `FlexLexer.h`, clean runtime interleaving of both scanners, optional `NOW WRAPPING.` output from scanner 2, and the final OK line.
