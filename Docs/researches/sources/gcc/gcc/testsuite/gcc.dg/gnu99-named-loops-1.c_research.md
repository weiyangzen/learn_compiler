# Research: sources/gcc/gcc/testsuite/gcc.dg/gnu99-named-loops-1.c

## Purpose
This file is a GCC testsuite case for `sources/gcc/gcc/testsuite/gcc.dg/gnu99-named-loops-1.c`. It exercises n3355 - Named loops. under `compile` mode.

## Important APIs/Data Structures
Defined entry points and helper bodies include `foo`. Key directive-level APIs are `#pragma GCC unroll 2`.

## Control Flow
This file is primarily parser/semantic-driver code rather than algorithmic code. It walks through 1 pragma-annotated construct(s), with each variant positioned so the compiler either accepts it or emits the nearby annotated diagnostic.

## Dependencies
Compiler configuration is part of the dependency surface: `-std=gnu99 -Wpedantic`. At harness level it depends on the GCC C front end plus the DejaGnu testsuite machinery interpreting embedded `dg-*` directives.

## Integration Points
The file integrates into the GCC testsuite as a `compile` case through embedded DejaGnu directives in the source itself.

## Risks
The main maintenance risk is diagnostic brittleness: wording, caret placement, or exact parse recovery behavior can change even when the underlying compiler behavior stays correct. Dialect-conformance cases are sensitive to evolving GNU/C23 parsing rules and to decisions about whether legacy GNU behavior remains accepted, pedwarned, or rejected.

## Test/Build Signals
Primary signal: `compile`. Key flags: `-std=gnu99 -Wpedantic`. Expected harness checks include 41 expected warning annotation(s).
