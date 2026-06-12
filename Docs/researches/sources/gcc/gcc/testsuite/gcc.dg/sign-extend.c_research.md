# Research: sources/gcc/gcc/testsuite/gcc.dg/sign-extend.c

## Purpose
Checks RTL expansion for signed 8-bit loads so the backend emits sign extension rather than zero extension.

## Important APIs/Data Structures
Defined functions: cs8.

## Control Flow
Control flow exists only to shape compiler, assembler, or linker behavior; the test signal comes from diagnostics, dumps, or link-time properties rather than an end-to-end runtime result.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration with the testsuite includes a post-build phase where `dg-final` checks compiler dumps or harness-produced execution results.

## Risks
The source records a previously fragile optimization or front-end corner case that could regress without obvious symptoms elsewhere.

## Test/Build Signals
dg-do expects `compile`. Key options: `-O1 -fdump-rtl-expand`. Observed test signals include `scan-rtl-dump`.
