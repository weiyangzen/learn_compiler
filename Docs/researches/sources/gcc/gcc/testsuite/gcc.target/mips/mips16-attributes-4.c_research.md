# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips16-attributes-4.c

## Purpose
Runtime-check a call from MIPS16 code through a volatile function pointer to a NOMIPS16 complex-return function.

## Important APIs/Data Structures
Defined entry points/helpers: `foo`, `__attribute__`, `main`.
Global state or fixtures: `f`.
External integration symbols: `abort`.

## Control Flow
The runtime `main`/test driver builds specific input cases, invokes wrappers around builtins or optimized code paths, and aborts on the first unexpected value. Several cases iterate through many helper functions to cover a whole predicate family rather than a single builtin.

## Dependencies
No local headers are included; the file depends on GCC builtins, attributes, and DejaGnu directives more than on C library structure.
Uses `abort` as the failure signal.
Target/ABI dependency is explicit in `dg-options`: `(-mips16)`.

## Integration Points
Integration is primarily with GCC target hooks and the DejaGnu harness rather than with other source files.
The effective target contract is encoded in the dg options: `(-mips16)`.

## Risks
- Runtime coverage aborts on the first mismatch, which is good for pinpointing regressions but means one failing case can hide later coverage in the same file.

## Test/Build Signals
- DejaGnu directives present: dg-do run ; dg-options "(-mips16)" .
- This is a runtime test: success is reaching normal process termination without `abort`.
