# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/rs6000-ldouble-3.c

## Purpose
Test accuracy of long double division (glibc bug 15396). It is a runnable testsuite case, so success depends on executing the compiled artifact under the encoded target constraints.

## Important APIs/Data Structures
Defined functions: main. Builtin surface: __builtin_fabsl. File-scope state includes a, b, r, expected.

## Control Flow
Execution is centered in `main`, which performs setup, triggers the operation under test, and exits successfully only when expectations hold.

## Dependencies
Harness dependencies: modes=run { target powerpc*-*-linux* powerpc*-*-darwin* powerpc*-*-aix* rs6000-*-*; options=-mlong-double-128.

## Integration Points
Integration is limited to the GCC testsuite harness and the target-specific backend selected by the file-local directives.

## Risks
Runtime validation fails hard via `abort`, so even small semantic drift in folding or instruction selection will surface immediately.

## Test/Build Signals
Build/test signals come from these directives: modes=run { target powerpc*-*-linux* powerpc*-*-darwin* powerpc*-*-aix* rs6000-*-*; options=-mlong-double-128. Runtime signal is a clean process exit; failures normally route through `abort`, a nonzero return, or explicit diagnostics before termination.

