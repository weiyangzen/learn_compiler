# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips16-attributes.c

## Purpose
Runtime-check all combinations of calls among `mips16`, `nomips16`, and default-mode functions.

## Important APIs/Data Structures
Defined entry points/helpers: `f1`, `f2`, `f3`, `g1`, `g2`, `g3`, `main`.

## Control Flow
The runtime `main`/test driver builds specific input cases, invokes wrappers around builtins or optimized code paths, and aborts on the first unexpected value. Several cases iterate through many helper functions to cover a whole predicate family rather than a single builtin.

## Dependencies
Headers: `stdlib.h`.
Uses `abort` as the failure signal and `exit` for success termination.
Target/ABI dependency is explicit in `dg-options`: `(-mips16) (REQUIRES_STDLIB)`.

## Integration Points
Integration is mostly through standard runtime headers and the GCC target-builtin surface rather than local project code.
The effective target contract is encoded in the dg options: `(-mips16) (REQUIRES_STDLIB)`.

## Risks
- Runtime coverage aborts on the first mismatch, which is good for pinpointing regressions but means one failing case can hide later coverage in the same file.

## Test/Build Signals
- DejaGnu directives present: dg-do run ; dg-options "(-mips16) (REQUIRES_STDLIB)" .
- This is a runtime test: success is reaching normal process termination without `abort`.
