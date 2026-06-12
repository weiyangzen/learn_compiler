# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vsx-builtin-17c.c

## Purpose
This test should run the same on any target that supports altivec/vmx instructions.  Intentionally not specifying cpu in order to test all code generation paths. Primary operation(s): `vec_insert`. This is a runtime self-check that only passes when the program reaches normal return without triggering `abort()`.

## Important APIs/Data Structures
Key builtin/intrinsic calls: `vec_insert`. Defined functions: `vector unsigned short s3(vector unsigned short v, unsigned short x)`, `vector unsigned short s7(vector unsigned short v, unsigned short x)`, `vector unsigned short s21(vector unsigned short v, unsigned short x)`, `vector unsigned short s30(vector unsigned short v, unsigned short x)`, `vector unsigned short ms3(vector unsigned short *vp, unsigned short x)`, `vector unsigned short ms7(vector unsigned short *vp, unsigned short x)`, `vector unsigned short ms21(vector unsigned short *vp, unsigned short x)`, `vector unsigned short ms30(vector unsigned short *vp, unsigned short x)`, `vector unsigned short ci(vector unsigned short v, int i, unsigned short x)`, `vector unsigned short mci(vector unsigned short *vp, int i, unsigned short x)`, .... Important data structures/constants: macro(s) `CONST0`, `CONST1`, `CONST2`, `CONST3`, `CONST4`, `CONST5`, `CONST6`, `CONST7`; vector type(s) `unsigned short`, `unsigned short ci`, `unsigned short mci`, `unsigned short ms21`, `unsigned short ms3`, `unsigned short ms30`, `unsigned short ms7`, `unsigned short s21`, ....

## Control Flow
Execution is organized around `s3`, `s7`, `s21`, `s30`, `ms3`, `ms7`, `ms21`, `ms30`, `ci`, `mci`, .... `main` constructs the test scenario, calls helper routines, and turns mismatches into hard failures for the harness. Control flow is mostly straight-line, with the function body serving as a thin wrapper around a single builtin or intrinsic call. There are 16 conditional branch points, typically for result validation, endian selection, or guarded helper paths. `abort()` appears at 17 failure sites, which is how runtime regressions are surfaced. The implementation uses 11 explicit `return` statements to hand the computed value back to the harness or caller.

## Dependencies
Headers: `<altivec.h>`. Harness/target requirements: `dg-require-effective-target vmx_hw`; `dg-options "-maltivec"`. The implementation depends on PowerPC vector builtin declarations from `<altivec.h>` and the backend lowering for the selected ISA level.

## Integration Points
The file is consumed by the GCC DejaGnu testsuite as a target-specific regression test. At runtime, the only outward signal is pass/fail: helper routines compute expected values locally and `abort()` if the backend-generated behavior diverges.

## Risks
The runtime oracle is encoded directly in constants and helper logic, so an incorrect expected value would invalidate the test.

## Test/Build Signals
Execution mode: `dg-do run`. Compiler options: `dg-options "-maltivec"`. Target gating: `dg-require-effective-target vmx_hw`. Runtime success is signaled by falling through to a normal return; any mismatch triggers `abort()` and fails the testcase immediately.
