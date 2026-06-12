# Research: sources/flex/tests/header_nr_main.c

## Purpose
This file is the non-reentrant driver for the generated-header smoke test. It verifies that declarations emitted into `header_nr_scanner.h` are sufficient for external code to configure and invoke the scanner.

## Important APIs / Data Structures
Important interfaces are generated globals `testin` and `testout`, plus the generated entry point `testlex()`.

## Control Flow
`main` ignores arguments, assigns `stdin` and `stdout` to generated globals, calls `testlex()`, prints `TEST RETURNING OK.`, and exits.

## Dependencies
It depends entirely on the generated header `header_nr_scanner.h` and linked scanner object.

## Integration Points
This file is the consumer of the emitted header API in non-reentrant mode. It validates that the header exports the expected globals and function prototypes.

## Risks
The driver does not verify return codes or token semantics. It only proves that external code can compile and call the scanner.

## Test / Build Signals
Successful compilation against the generated header and clean runtime execution over `header_nr.txt` are the intended signals.
