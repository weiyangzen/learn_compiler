# Research: sources/gcc/gcc/testsuite/c-c++-common/torture/vector-shift2.c

## Purpose
- Runtime torture test for vector shift operators. It checks left and right shifts on signed and unsigned vectors, including compound-assignment forms and lane-by-lane scalar equivalence.

## Important APIs/data structures
- `Functions`: main.
- `Low-level hooks`: macros vector, vidx, uint, builtins __builtin_abort, attributes vector_size((elcount)*sizeof(type.

## Control flow
- `main` is present and the test outcome comes from its local scalar/vector operations and explicit abort checks.

## Dependencies
- `Direct dependencies`: none beyond the default testsuite runtime and compiler front end.

## Integration points
- `DejaGnu integration`: the file relies on compile/run success, warnings, or target selection rather than a large explicit output oracle.
- Torture cases integrate with GCC's code generation pipeline by keeping the test logic small but ABI-sensitive, so they stress lowering rather than a large harness.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.

## Test/build signals
- `Mode`: `dg-do run` with 61 source line(s) in this file.
- `Harness signals`: success is mostly determined by compiling or running cleanly with the configured options.
