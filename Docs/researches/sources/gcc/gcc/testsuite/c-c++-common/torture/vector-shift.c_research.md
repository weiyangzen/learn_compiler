# Research: sources/gcc/gcc/testsuite/c-c++-common/torture/vector-shift.c

## Purpose
- Test left shift followed by a right shift, numbers should be back as numbers are all small numbers and no lose of precision happens.

## Important APIs/data structures
- `Functions`: main.
- `Low-level hooks`: macros vector, TEST, builtins __builtin_abort, __builtin_memcmp, attributes vector_size(sizeof(int)*4).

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
- `Mode`: `dg-do run` with 50 source line(s) in this file.
- `Harness signals`: success is mostly determined by compiling or running cleanly with the configured options.
