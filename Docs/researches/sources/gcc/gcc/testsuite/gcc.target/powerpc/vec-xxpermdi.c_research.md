# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-xxpermdi.c

## Purpose
Added for PR79261 to test that vec_xxpermdi works correctly for both BE and LE targets. Primary operation(s): `vec_xxpermdi`. This is a runtime self-check that only passes when the program reaches normal return without triggering `abort()`.

## Important APIs/Data Structures
Key builtin/intrinsic calls: `vec_xxpermdi`. Defined functions: `int main()`. Important data structures/constants: vector type(s) `double vdx`, `double vdy`, `double vdz`, `float vfx`, `float vfy`, `float vfz`, `signed char vscx`, `signed char vscy`, ....

## Control Flow
Execution is organized around `main`. `main` constructs the test scenario, calls helper routines, and turns mismatches into hard failures for the harness. Control flow is mostly straight-line, with the function body serving as a thin wrapper around a single builtin or intrinsic call. There are 6 conditional branch points, typically for result validation, endian selection, or guarded helper paths. `abort()` appears at 7 failure sites, which is how runtime regressions are surfaced. The implementation uses 1 explicit `return` statement to hand the computed value back to the harness or caller.

## Dependencies
Headers: `<altivec.h>`. Harness/target requirements: `dg-require-effective-target vsx_hw`; `dg-options "-O2 -mvsx"`. The implementation depends on PowerPC vector builtin declarations from `<altivec.h>` and the backend lowering for the selected ISA level.

## Integration Points
The file is consumed by the GCC DejaGnu testsuite as a target-specific regression test. At runtime, the only outward signal is pass/fail: helper routines compute expected values locally and `abort()` if the backend-generated behavior diverges.

## Risks
The runtime oracle is encoded directly in constants and helper logic, so an incorrect expected value would invalidate the test.

## Test/Build Signals
Execution mode: `dg-do run`. Compiler options: `dg-options "-O2 -mvsx"`. Target gating: `dg-require-effective-target vsx_hw`. Runtime success is signaled by falling through to a normal return; any mismatch triggers `abort()` and fails the testcase immediately.
