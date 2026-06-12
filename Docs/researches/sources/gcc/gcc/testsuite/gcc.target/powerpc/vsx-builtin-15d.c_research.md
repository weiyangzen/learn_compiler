# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vsx-builtin-15d.c

## Purpose
This test should run the same on any target that supports vsx instructions.  Intentionally not specifying cpu in order to test all code generation paths. Primary operation(s): `vec_insert`. This is a runtime self-check that only passes when the program reaches normal return without triggering `abort()`.

## Important APIs/Data Structures
Key builtin/intrinsic calls: `vec_insert`. Defined functions: `vector double e0(vector double v, double x)`, `vector double e1(vector double v, double x)`, `vector double e2(vector double v, double x)`, `vector double e3(vector double v, double x)`, `vector double me0(vector double *vp, double x)`, `vector double me1(vector double *vp, double x)`, `vector double me2(vector double *vp, double x)`, `vector double me3(vector double *vp, double x)`, `vector double ei(vector double v, int i, double x)`, `vector double mei(vector double *vp, int i, double x)`, .... Important data structures/constants: macro(s) `CONST0`, `CONST1`, `CONST2`, `CONST3`; vector type(s) `double`, `double dv`, `double e0`, `double e1`, `double e2`, `double e3`, `double ei`, `double me0`, ....

## Control Flow
Execution is organized around `e0`, `e1`, `e2`, `e3`, `me0`, `me1`, `me2`, `me3`, `ei`, `mei`, .... `main` constructs the test scenario, calls helper routines, and turns mismatches into hard failures for the harness. Control flow is mostly straight-line, with the function body serving as a thin wrapper around a single builtin or intrinsic call. There are 16 conditional branch points, typically for result validation, endian selection, or guarded helper paths. `abort()` appears at 17 failure sites, which is how runtime regressions are surfaced. The implementation uses 11 explicit `return` statements to hand the computed value back to the harness or caller.

## Dependencies
Headers: `<altivec.h>`. Harness/target requirements: `dg-require-effective-target vsx_hw`; `dg-options "-mvsx -O3"`. The implementation depends on PowerPC vector builtin declarations from `<altivec.h>` and the backend lowering for the selected ISA level.

## Integration Points
The file is consumed by the GCC DejaGnu testsuite as a target-specific regression test. At runtime, the only outward signal is pass/fail: helper routines compute expected values locally and `abort()` if the backend-generated behavior diverges.

## Risks
`__int128` support is part of the contract here, so failures may reflect type lowering issues rather than only the named intrinsic. The runtime oracle is encoded directly in constants and helper logic, so an incorrect expected value would invalidate the test.

## Test/Build Signals
Execution mode: `dg-do run { target int128 }`. Compiler options: `dg-options "-mvsx -O3"`. Target gating: `dg-require-effective-target vsx_hw`. Runtime success is signaled by falling through to a normal return; any mismatch triggers `abort()` and fails the testcase immediately.
