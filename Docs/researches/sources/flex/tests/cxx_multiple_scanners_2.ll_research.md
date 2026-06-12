# Research: sources/flex/tests/cxx_multiple_scanners_2.ll

## Purpose
This is the second C++ scanner in the multi-scanner coexistence test. It complements `cxx_multiple_scanners_1.ll` by using a different prefix, different token codes, and a custom `yywrap()` override.

## Important APIs / Data Structures
Important pieces are `%option prefix="S2_"`, start conditions `OFF` and `ON`, return codes `3` through `7`, and the generated class method override `int S2_FlexLexer::yywrap()`.

## Control Flow
The state machine mirrors the first scanner structurally: `on` pushes `ON`, `off` pushes `OFF`, and other characters return a neutral code. Secondary states pop on the next character and return state-specific values. At EOF, `yywrap()` prints `NOW WRAPPING.` and returns `1` to terminate scanning.

## Dependencies
It depends on flex C++ generation and the shared main harness. The override also requires iostream support.

## Integration Points
This file demonstrates that a generated prefixed lexer class can safely override `yywrap()` while coexisting with another generated lexer class in the same executable. It is used directly by `cxx_multiple_scanners_main.cc`.

## Risks
Only EOF behavior is customized, so broader virtual-method override coverage is absent. The scanner still relies on the harness rather than local assertions to detect interference between the two scanner classes.

## Test / Build Signals
The key signals are successful compilation of both lexer classes, visible `NOW WRAPPING.` at EOF for this scanner, and a final shared OK message from the harness.
