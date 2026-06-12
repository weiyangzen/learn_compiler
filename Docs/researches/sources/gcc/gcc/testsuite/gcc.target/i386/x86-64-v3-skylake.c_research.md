# Research: sources/gcc/gcc/testsuite/gcc.target/i386/x86-64-v3-skylake.c

## Purpose
- Checks x86-64 micro-architecture level v3 feature aggregation, often by scanning emitted ELF note properties or validating option interactions for that level.

## Important APIs/Data Structures
- The file keeps its API surface intentionally small: one or more local test functions plus DejaGnu directives are enough to expose the targeted backend behavior.

## Control Flow
- The driver requests `compile` mode, so success is defined by compilation and the post-compile scans rather than executing generated code.
- Feature selection is controlled by compiler options `-mabi=sysv -march=skylake -march=x86-64-v3`, which narrows the backend path under test.

## Dependencies
- The real harness dependency is DejaGnu: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives supply the execution mode and oracle.

## Integration Points
- Within GCC this file integrates into the target-specific testsuite shard for its architecture; it contributes one narrow oracle that the DejaGnu harness runs alongside adjacent regressions.

## Risks
- The oracle is tightly coupled to the exact option set, so unrelated default-flag changes can flip the observed path and create surprising failures.

## Test/Build Signals
- Build mode: `compile`.
- Key flags: `-mabi=sysv -march=skylake -march=x86-64-v3`.
