# Research: sources/gcc/gcc/testsuite/c-c++-common/pointer-to-fn1.c

## Purpose
This regression checks GCC handling of a function-pointer corner case, with a tiny program designed to preserve a specific parser, type-system, or code-generation behavior.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `g`.

## Control Flow
The file is organized around `g`, which contains the entire test scenario.

## Dependencies
- Compilation flags pinned by the test: `-fpermissive -fcf-protection`, `-std=gnu17`, `-std=c++11`.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.

## Risks
- The main risk is overfitting to a very small reproducer: it protects one compiler behavior well, but adjacent cases may still regress unnoticed.

## Test/Build Signals
- Primary harness action: `compile { target i?86-*-* x86_64-*-*`.
- Pinned build flags: `-fpermissive -fcf-protection`, `-std=gnu17`, `-std=c++11`.
