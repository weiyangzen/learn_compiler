# Research: sources/flex/tests/header_nr_scanner.l

## Purpose
This scanner exists to force flex to emit a standalone header for a non-reentrant scanner and to ensure that generated declarations are usable from external code.

## Important APIs / Data Structures
Important options are `%option prefix="test"` and `%option header="header_nr_scanner.h"`. The scanner itself exposes generated globals and `testlex()` through that header.

## Control Flow
The scanner has one rule, `.|\n`, which ignores all input. There is no custom EOF or token logic because the emitted header, not scanning semantics, is under test.

## Dependencies
It includes `stdio.h`, `stdlib.h`, and `config.h`, and depends on flex header emission support.

## Integration Points
Its output is consumed by `header_nr_main.c`, which includes the generated header and uses the exported symbols directly.

## Risks
Because the scanner does almost nothing, runtime coverage is negligible. Bugs in less common generated declarations could still hide if the main program does not touch them.

## Test / Build Signals
The key signal is that `header_nr_main.c` compiles and links using the emitted header, then runs and prints the standard OK line.
