# Research: sources/gcc/gcc/testsuite/gcc.dg/gnu11-empty-init-warn-2.c

## Purpose
This file is a GCC testsuite case for `sources/gcc/gcc/testsuite/gcc.dg/gnu11-empty-init-warn-2.c`. It exercises test that GNU11 warnings are only produced (when enabled for unions) about initializers that might not zero padding bits of unions. under `run` mode.

## Important APIs/Data Structures
Defined entry points and helper bodies include `main`. Important data-shape coverage comes from structs `A`, `B`, `C`, `D`, `E`, `F`; unions `U`, `V`.

## Control Flow
Runtime control flow centers on `main`, which constructs the test inputs inline and relies on successful compilation plus normal process exit as the pass condition. The interesting execution path is usually linear; most assertions are implicit in whether the source compiles, emits the annotated warnings, and returns normally.

## Dependencies
Compiler configuration is part of the dependency surface: `-std=gnu11 -Wzero-init-padding-bits=unions`. At harness level it depends on the GCC C front end plus the DejaGnu testsuite machinery interpreting embedded `dg-*` directives.

## Integration Points
The file integrates into the GCC testsuite as a `run` case through embedded DejaGnu directives in the source itself.

## Risks
The main maintenance risk is diagnostic brittleness: wording, caret placement, or exact parse recovery behavior can change even when the underlying compiler behavior stays correct. Dialect-conformance cases are sensitive to evolving GNU/C23 parsing rules and to decisions about whether legacy GNU behavior remains accepted, pedwarned, or rejected.

## Test/Build Signals
Primary signal: `run`. Key flags: `-std=gnu11 -Wzero-init-padding-bits=unions`. Expected harness checks include 4 expected warning annotation(s).
