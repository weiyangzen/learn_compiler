# Research: sources/gcc/gcc/testsuite/gcc.dg/decl-6.c

## Purpose
This file is a GCC testsuite case for C declaration parsing and semantic analysis. It uses a minimized declaration or code-generation scenario to keep the stimulus small while forcing the compiler to exercise the `decl-6.c` scenario.

## Important APIs/Data Structures
- Function definitions: foo1, foo2
- Top-level objects or constants: extern int var

## Control Flow
The file defines 2 function(s) and each body is essentially straight-line, using the declarations solely to force compilation and debug emission.

## Dependencies
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Integration stays narrow: the file is a reduced reproduction fed directly into GCC testsuite compilation and result scanning.

## Risks
- Because the source is minimal, it may miss adjacent cases; it validates one narrow regression or encoding path rather than broad language coverage.

## Test/Build Signals
- /* { dg-do compile } */
