# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/dump-new-function-3.c

## Purpose
This file is a GCC OpenMP testsuite case for `sources/gcc/gcc/testsuite/gcc.dg/gomp/dump-new-function-3.c`. It checks parsing, semantic analysis, or lowering of the OpenMP constructs present in the source under `compile` mode.

## Important APIs/Data Structures
Defined entry points and helper bodies include `foo`.

## Control Flow
Control flow is lightweight and localized to `foo`. These bodies mainly instantiate the syntax under test and keep surrounding logic simple so the observable signal comes from front-end acceptance, diagnostics, or dump output.

## Dependencies
Compiler configuration is part of the dependency surface: `-O2 -ftree-parallelize-loops=2 -fdump-tree-gimple`. At harness level it depends on GCC OpenMP support, the DejaGnu driver, and in many cases dump scanners that match the compiler-generated `GOMP_*` expansion or specific diagnostics.

## Integration Points
The file integrates into the GCC testsuite as a `compile` case through embedded DejaGnu directives in the source itself. `dg-final` post-processing is present (1 instance(s)), so success also depends on dump or RTL/tree scan patterns after compilation. Integration is not limited to pass/fail diagnostics; it also verifies that specific internal dump text survives the relevant compilation phase names recorded in the directives.

## Risks
Dump-based expectations are coupled to internal pass names and emitted text, so optimizer refactors or dump formatting changes can break the test without a user-visible regression. OpenMP cases are also sensitive to clause grammar changes and to whether lowering chooses combined runtime entry points or different canonical loop forms.

## Test/Build Signals
Primary signal: `compile`. Key flags: `-O2 -ftree-parallelize-loops=2 -fdump-tree-gimple`. Expected harness checks include 1 post-pass scan(s).
