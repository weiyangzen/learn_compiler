# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/bug-1.c

## Purpose
- Checks a subtle VMX memory interaction by walking a page-aligned view of a large static `vector float` array and verifying that untouched pages remain zero-filled.
- The regression focus is on alignment arithmetic, page stepping, and static storage initialization rather than vector arithmetic itself.

## Important APIs and Data Structures
- The global `big` array is declared as `static vector float big[NPAGES*4096/16] = { {1,1,1,1} };` so only the earliest elements are explicitly initialized.
- Function `f` uses `vec_all_eq` to compare page-spaced vectors against an all-zero literal after manually page-aligning the starting pointer.

## Control Flow
- `main()` calls `f(big)`, and `f` rounds the pointer up to a page boundary, skips a configurable number of pages, then checks one vector from each later page.
- On mismatch it prints the failing page and increments `failed`; `main()` aborts if any mismatch was recorded.

## Dependencies
- Includes `<altivec.h>` for VMX or VSX vector types and builtin interfaces.
- Uses `<stdlib.h>` for `abort()` or other runtime support.
- Uses `<stdio.h>` for diagnostic output.
- Uses `<stddef.h>` for pointer-sized arithmetic types such as `ptrdiff_t`.

## Integration Points
- The test depends on standard headers for pointer arithmetic and diagnostics plus `<altivec.h>` for vector comparison.
- It integrates with the target runtime model for zero-initialized static storage and with the compiler's layout of large vector arrays.

## Risks
- The test assumes page size `4096`, so it is tightly coupled to the environment it was written for.
- It inspects only one vector per page, so localized corruption outside those sampled positions would go unnoticed.

## Test and Build Signals
- Passing requires silent completion; any failing page emits a diagnostic and ends in `abort()`.
