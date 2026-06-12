# Research: sources/gcc/gcc/testsuite/gcc.dg/vshift-4.c

## Purpose
This test specializes `vshift-3.c` by redefining the shift-count macro so all shifts use the constant `3`, regardless of the passed variable. It stresses constant-propagated shift optimization paths.

## Important APIs/data structures
- `#define S(x) 3`
- `#include "vshift-3.c"` reuses the full scalar-count test logic with the overridden macro.

## Control flow
- Inherited from `vshift-3.c`, but every reference to `S(b)` or `S(e)` becomes the literal constant `3`.
- The runtime checks compare against the same constant-shift references.

## Dependencies
- Depends on the shared base test and macro substitution behavior.

## Integration points
- Focuses on optimization correctness when shift counts fold to compile-time constants in loop kernels.

## Risks
- The include-and-override structure is concise but indirect.

## Test/build signals
- `dg-do run`.
- `dg-options "-O3"`.
- Runtime success is inherited from the constant-shift instantiation of `vshift-3.c`.
