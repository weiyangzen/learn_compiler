# Research: sources/gcc/gcc/testsuite/gcc.target/pru/regio-decl.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/pru/regio-decl.c` is a negative `pru` regression test. It deliberately constructs an unsupported combination so GCC must emit the expected diagnostic while preserving validation around PRU `__regio_symbol` register I/O declarations and access lowering.

## Important APIs/data structures
File-scope objects or declarations used as fixtures: __R30, __R31, __R32.

## Control flow
There is no intended runtime path. GCC reaches the marked invalid construct during parsing or lowering, and the expected error or warning text becomes the success condition.

## Dependencies
Direct includes: <stdint.h>. Primary compiler flags: -O1.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what observable behavior counts as success.

## Risks
Diagnostic checks are coupled to exact wording and to where GCC chooses to report the issue, which makes them sensitive to message cleanup.

## Test/build signals
`dg-do` modes: compile. Key option strings: -O1. Expected diagnostics: variables in '__regio_symbol' address space must be declared 'extern', variables in '__regio_symbol' address space must be declared 'volatile', register name '__R32' not recognized in '__regio_symbol' address space.
