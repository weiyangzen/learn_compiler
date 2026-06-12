# Research: sources/flex/tests/header_r_scanner.l

## Purpose
This scanner exists to generate a reentrant scanner header and expose the full set of reentrant APIs needed by `header_r_main.c`. The lexical behavior is deliberately trivial because API shape is the real subject.

## Important APIs / Data Structures
Important options are `%option reentrant`, `%option prefix="test"`, and `%option header="header_r_scanner.h"`. The generated header should declare scanner lifecycle, stream accessors, text accessors, line accessors, and extra-data accessors.

## Control Flow
The scanner ignores every character via `.|\n { }`. That keeps runtime simple while still allowing accessor calls during scanning.

## Dependencies
It depends on `config.h` and flex reentrant header-generation support.

## Integration Points
Its generated header is consumed directly by `header_r_main.c`, which attempts to use many exported functions in one place.

## Risks
Since token logic is irrelevant here, semantic scanner bugs can go unnoticed. The test is narrowly about declaration completeness and linkage.

## Test / Build Signals
Passing signals are clean generation of `header_r_scanner.h`, successful compilation of `header_r_main.c` against it, and successful runtime calls to the exported APIs.
