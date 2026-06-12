# Research: sources/gcc/gcc/testsuite/gcc.target/ia64/fpreg-1.c

## Purpose
- Exercises IA-64 floating-point register passing or allocation behavior in a focused regression test.

## Important APIs/Data Structures
- Defines the executable test surface in `f`.

## Control Flow
- The driver requests `compile` mode, so success is defined by compilation and the post-compile scans rather than executing generated code.
- This file also encodes a negative-path oracle: the compiler is expected to report `invalid conversion to '__fpreg'; invalid operation on '__fpreg'; invalid type argument` at a precise source location.

## Dependencies
- The real harness dependency is DejaGnu: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives supply the execution mode and oracle.

## Integration Points
- Within GCC this file integrates into the target-specific testsuite shard for its architecture; it contributes one narrow oracle that the DejaGnu harness runs alongside adjacent regressions.

## Risks
- The oracle is tightly coupled to the exact option set, so unrelated default-flag changes can flip the observed path and create surprising failures.
- Because this is a minimized PR reproducer, future maintainers may not have much semantic context beyond the directives; that makes accidental weakening of the regression guard more likely.

## Test/Build Signals
- Build mode: `compile`.
- Negative test signal: the compile is expected to emit `invalid conversion to '__fpreg'`.
