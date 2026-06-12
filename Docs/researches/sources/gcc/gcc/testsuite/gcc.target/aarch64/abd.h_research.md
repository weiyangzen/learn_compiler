# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/abd.h

## Purpose
This header provides macro templates shared by the AArch64 absolute-difference idiom tests. It centralizes the loop kernels so multiple source files can probe different type combinations and vectorization outcomes consistently.

## Important APIs/Data Structures
Preprocessor hooks/macros used here include TEST1, TEST2, TEST3, TEST1, TEST2, TEST3.

## Control Flow
This header contains no standalone execution path. It expands into loop-based kernels when included from the sibling tests, letting those tests switch between hand-written idioms and builtin-abs forms without duplicating bodies.

## Dependencies
Dependencies are intentionally narrow; most tests rely only on the compiler, the DejaGnu harness, and any explicitly included target headers.

## Integration Points
These tests integrate with the standard GCC target testsuite flow: compile or run under AArch64-specific options, then inspect either program behavior or emitted assembly. This source carries little or no inline DejaGnu metadata, which suggests surrounding `.exp` logic or historical testsuite conventions provide the build context.

## Risks
The dominant risk is overfitting to one minimal reproducer: it gives a precise regression signal, but it may not cover nearby variants of the same compiler subsystem.

## Test/Build Signals
Inline test metadata is sparse here. The strongest build signal is simply whether the translation unit compiles, links, or behaves correctly inside the surrounding testsuite driver.
