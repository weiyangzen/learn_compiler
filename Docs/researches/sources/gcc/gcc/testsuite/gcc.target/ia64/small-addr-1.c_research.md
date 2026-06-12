# Research: sources/gcc/gcc/testsuite/gcc.target/ia64/small-addr-1.c

## Purpose
- Checks IA-64 small-address model handling and the relocations or addressing patterns selected under that model.

## Important APIs/Data Structures
- Defines the executable test surface in `foo`.

## Control Flow
- The driver requests `compile` mode, so success is defined by compilation and the post-compile scans rather than executing generated code.
- Feature selection is controlled by compiler options `-O2`, which narrows the backend path under test.

## Dependencies
- It also depends on externally provided symbols such as `__attribute__`, which are either libc functions or harness-visible declarations.
- The real harness dependency is DejaGnu: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives supply the execution mode and oracle.

## Integration Points
- Within GCC this file integrates into the target-specific testsuite shard for its architecture; it contributes one narrow oracle that the DejaGnu harness runs alongside adjacent regressions.

## Risks
- The oracle is tightly coupled to the exact option set, so unrelated default-flag changes can flip the observed path and create surprising failures.

## Test/Build Signals
- Build mode: `compile`.
- Key flags: `-O2`.
