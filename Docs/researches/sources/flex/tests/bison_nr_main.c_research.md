# Research: sources/flex/tests/bison_nr_main.c

## Purpose
This file is the minimal driver for the non-reentrant Bison/Flex integration test. Its only job is to connect stdin to the generated scanner globals and invoke the prefixed parser.

## Important APIs / Data Structures
Important APIs are the generated global `testin` stream handle and the generated parser entry point `testparse()`. There are no custom data structures beyond standard `argc`/`argv`.

## Control Flow
`main` ignores its arguments, assigns `stdin` to `testin`, optionally leaves a commented `yydebug` toggle for troubleshooting, calls `testparse()`, and returns success unconditionally after the parser finishes.

## Dependencies
It depends on generated headers `bison_nr_parser.h` and `bison_nr_scanner.h`, which must provide the prefixed declarations. Runtime behavior depends entirely on the linked scanner/parser objects.

## Integration Points
The file is the entry point that turns the scanner/parser pair into an executable test. It bridges the generated non-reentrant scanner global input mechanism with the parser contract expected by `bison_nr_parser.y`.

## Risks
Because it does not inspect the parser return value, some error signaling conventions could be missed if the generated parser reports failure only through its return code. The driver also assumes stdin is the desired input source.

## Test / Build Signals
Successful compilation proves the generated headers interoperate. At runtime, correctness is inferred from the parser finishing without aborting and from expected stdout reproduction of `bison_nr.txt`.
