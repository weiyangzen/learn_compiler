# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec_perm-runnable-i128.c

## Purpose
Use a for loop to check each byte manually so the test case will run with ISA 2.06. Return 1 if they match, 0 otherwise. Primary operation(s): `vec_xxpermdi`. This is a runtime self-check that only passes when the program reaches normal return without triggering `abort()`.

## Important APIs/Data Structures
Key builtin/intrinsic calls: `vec_xxpermdi`. Defined functions: `void print_i128(unsigned __int128 val)`, `int check_u128_result(vector unsigned __int128 vresult_u128, vector unsigned __int128 expected_vresult_u128)`, `int check_s128_result(vector signed __int128 vresult_s128, vector signed __int128 expected_vresult_s128)`, `int main(int argc, char *argv [])`. Important data structures/constants: union(s) `convert_union`; macro(s) `DEBUG`; vector type(s) `signed __int128`, `signed __int128    s128`, `signed __int128 expected_vresult_s128`, `signed __int128 src_va_s128`, `signed __int128 src_vb_s128`, `signed __int128 vresult_s128`, `unsigned __int128`, `unsigned __int128  u128`, ....

## Control Flow
Execution is organized around `print_i128`, `check_u128_result`, `check_s128_result`, `main`. `main` constructs the test scenario, calls helper routines, and turns mismatches into hard failures for the harness. The source contains 1 loop construct, used to enumerate sample inputs, vector lanes, or memory iterations before checking results. There are 22 conditional branch points, typically for result validation, endian selection, or guarded helper paths. `abort()` appears at 5 failure sites, which is how runtime regressions are surfaced. The implementation uses 4 explicit `return` statements to hand the computed value back to the harness or caller.

## Dependencies
Headers: `<altivec.h>`, `<stdio.h>`. Harness/target requirements: `dg-require-effective-target vmx_hw`; `dg-options "-maltivec -O2 "`. The implementation depends on PowerPC vector builtin declarations from `<altivec.h>` and the backend lowering for the selected ISA level.

## Integration Points
The file is consumed by the GCC DejaGnu testsuite as a target-specific regression test. The source also integrates with GCC predefined endianness macros so one test body can validate both big-endian and little-endian lane expectations. At runtime, the only outward signal is pass/fail: helper routines compute expected values locally and `abort()` if the backend-generated behavior diverges.

## Risks
Endian-dependent lane ordering is a key risk because the expected result changes across big-endian and little-endian targets. `__int128` support is part of the contract here, so failures may reflect type lowering issues rather than only the named intrinsic. The runtime oracle is encoded directly in constants and helper logic, so an incorrect expected value would invalidate the test.

## Test/Build Signals
Execution mode: `dg-do run { target  int128 }`. Compiler options: `dg-options "-maltivec -O2 "`. Target gating: `dg-require-effective-target vmx_hw`. Runtime success is signaled by falling through to a normal return; any mismatch triggers `abort()` and fails the testcase immediately.
