# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/bug-2.c

## Purpose
- Validates scalar/vector argument passing for a function where a `vector unsigned char` parameter appears between ordinary scalar parameters.
- The bug pattern it guards against is misordered or misaligned argument delivery at the call boundary.

## Important APIs and Data Structures
- The expected vector payload is captured in the static global `value`.
- `initn_c` checks six scalar parameters and one vector parameter using `check()` and `vec_all_eq`.

## Control Flow
- `test()` performs a single call `initn_c(3, 4, 5, 6, 1, value, 7)` with mixed scalar and vector arguments.
- Inside `initn_c`, each incoming parameter is validated immediately, making the control flow a direct ABI sanity check.

## Dependencies
- Includes `harness.h`, which supplies `check()` and a generated `main()` wrapper around `test()`.

## Integration Points
- This file integrates with `harness.h` and the PowerPC/VMX calling convention for mixed parameter lists.
- It complements `bug-3.c`, which stresses a slightly different position and local-copy pattern for vector arguments.

## Risks
- Coverage is narrow: there is one concrete calling shape and one vector type.
- If an ABI regression only affects returns, varargs, or other vector widths, this source will not expose it.

## Test and Build Signals
- `harness.h` supplies `main()` and `check()`, so a clean run is defined by zero `fail ...` prints and no final `abort()`.
- Each parameter is checked independently, so the failing label identifies which argument position broke.
