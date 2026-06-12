# Research: sources/gcc/gcc/testsuite/gcc.target/i386/x86-64-v3-msabi.c

## Purpose
- Checks x86-64 micro-architecture level v3 feature aggregation, often by scanning emitted ELF note properties or validating option interactions for that level.

## Important APIs/Data Structures
- Includes `x86-64-v3.c` to reach target intrinsics or shared test harness helpers.

## Control Flow
- The driver requests `compile` mode, so success is defined by compilation and the post-compile scans rather than executing generated code.
- Feature selection is controlled by compiler options `-mabi=ms -march=x86-64-v3`, which narrows the backend path under test.

## Dependencies
- Direct source dependencies are the included headers `x86-64-v3.c`.
- The real harness dependency is DejaGnu: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives supply the execution mode and oracle.

## Integration Points
- Within GCC this file integrates into the target-specific testsuite shard for its architecture; it contributes one narrow oracle that the DejaGnu harness runs alongside adjacent regressions.

## Risks
- The oracle is tightly coupled to the exact option set, so unrelated default-flag changes can flip the observed path and create surprising failures.

## Test/Build Signals
- Build mode: `compile`.
- Key flags: `-mabi=ms -march=x86-64-v3`.
