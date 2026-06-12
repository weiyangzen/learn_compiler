# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vsx-builtin-16b.c

## Purpose
This test should run the same on any target that supports altivec/dfp instructions.  Intentionally not specifying cpu in order to test all code generation paths. Primary operation(s): `__builtin_vec_extract`. This is a runtime self-check that only passes when the program reaches normal return without triggering `abort()`.

## Important APIs/Data Structures
Key builtin/intrinsic calls: `__builtin_vec_extract`. Defined functions: `unsigned char c0(vector unsigned char v)`, `unsigned char c9(vector unsigned char v)`, `unsigned char c21(vector unsigned char v)`, `unsigned char c30(vector unsigned char v)`, `unsigned char mc0(vector unsigned char *vp)`, `unsigned char mc9(vector unsigned char *vp)`, `unsigned char mc21(vector unsigned char *vp)`, `unsigned char mc30(vector unsigned char *vp)`, `unsigned char ci(vector unsigned char v, int i)`, `unsigned char mci(vector unsigned char *vp, int i)`, .... Important data structures/constants: macro(s) `CONST0`, `CONST1`, `CONST2`, `CONST3`, `CONST4`, `CONST5`, `CONST6`, `CONST7`, `CONST8`, `CONST9`, ...; vector type(s) `unsigned char`, `unsigned char cv`, `unsigned char v`.

## Control Flow
Execution is organized around `c0`, `c9`, `c21`, `c30`, `mc0`, `mc9`, `mc21`, `mc30`, `ci`, `mci`, .... `main` constructs the test scenario, calls helper routines, and turns mismatches into hard failures for the harness. Control flow is mostly straight-line, with the function body serving as a thin wrapper around a single builtin or intrinsic call. There are 16 conditional branch points, typically for result validation, endian selection, or guarded helper paths. `abort()` appears at 17 failure sites, which is how runtime regressions are surfaced. The implementation uses 11 explicit `return` statements to hand the computed value back to the harness or caller.

## Dependencies
Headers: `<altivec.h>`. Harness/target requirements: `dg-require-effective-target vmx_hw`; `dg-options "-maltivec -O3"`. The implementation depends on PowerPC vector builtin declarations from `<altivec.h>` and the backend lowering for the selected ISA level.

## Integration Points
The file is consumed by the GCC DejaGnu testsuite as a target-specific regression test. At runtime, the only outward signal is pass/fail: helper routines compute expected values locally and `abort()` if the backend-generated behavior diverges.

## Risks
The runtime oracle is encoded directly in constants and helper logic, so an incorrect expected value would invalidate the test.

## Test/Build Signals
Execution mode: `dg-do run`. Compiler options: `dg-options "-maltivec -O3"`. Target gating: `dg-require-effective-target vmx_hw`. Runtime success is signaled by falling through to a normal return; any mismatch triggers `abort()` and fails the testcase immediately.
