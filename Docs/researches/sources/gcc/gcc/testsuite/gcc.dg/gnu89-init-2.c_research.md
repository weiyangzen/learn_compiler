# Research: sources/gcc/gcc/testsuite/gcc.dg/gnu89-init-2.c

## Purpose
This file is a GCC testsuite case for `sources/gcc/gcc/testsuite/gcc.dg/gnu89-init-2.c`. It exercises test whether __compound_literal.* objects are not emitted unless they are actually needed. under `compile` mode.

## Important APIs/Data Structures
Important data-shape coverage comes from structs `A`, `B`, `C`, `D`.

## Control Flow
The file has little dynamic control flow; its role is to provide a compact syntactic specimen whose observable behavior is the compiler response, not runtime computation.

## Dependencies
Compiler configuration is part of the dependency surface: `-std=gnu89 -O2`. At harness level it depends on the GCC C front end plus the DejaGnu testsuite machinery interpreting embedded `dg-*` directives.

## Integration Points
The file integrates into the GCC testsuite as a `compile` case through embedded DejaGnu directives in the source itself. `dg-final` post-processing is present (1 instance(s)), so success also depends on dump or RTL/tree scan patterns after compilation.

## Risks
Dialect-conformance cases are sensitive to evolving GNU/C23 parsing rules and to decisions about whether legacy GNU behavior remains accepted, pedwarned, or rejected.

## Test/Build Signals
Primary signal: `compile`. Key flags: `-std=gnu89 -O2`. Expected harness checks include 1 post-pass scan(s).
