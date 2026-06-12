# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-strir-20.c

## Purpose
See vec-strir-21.c for the same test with -O2 optimization. Primary operation(s): `vec_all_eq`, `vec_strir`, `vec_strir_p`. This is a runtime self-check that only passes when the program reaches normal return without triggering `abort()`.

## Important APIs/Data Structures
Key builtin/intrinsic calls: `vec_all_eq`, `vec_strir`, `vec_strir_p`. Defined functions: `vector unsigned short doString(vector unsigned short *vp)`, `int main(int argc, short *argv [])`. Important data structures/constants: vector type(s) `unsigned short`, `unsigned short
doString`, `unsigned short composed_string`, `unsigned short expected0`, `unsigned short expected1`, `unsigned short expected2`, `unsigned short expected3`, `unsigned short result`.

## Control Flow
Execution is organized around `doString`, `main`. `main` constructs the test scenario, calls helper routines, and turns mismatches into hard failures for the harness. Control flow is mostly straight-line, with the function body serving as a thin wrapper around a single builtin or intrinsic call. There are 6 conditional branch points, typically for result validation, endian selection, or guarded helper paths. `abort()` appears at 5 failure sites, which is how runtime regressions are surfaced. The implementation uses 2 explicit `return` statements to hand the computed value back to the harness or caller.

## Dependencies
Headers: `<altivec.h>`. Harness/target requirements: `dg-require-effective-target power10_ok`; `dg-options "-O1 -mdejagnu-cpu=power10"`. The implementation depends on PowerPC vector builtin declarations from `<altivec.h>` and the backend lowering for the selected ISA level.

## Integration Points
The file is consumed by the GCC DejaGnu testsuite as a target-specific regression test. At runtime, the only outward signal is pass/fail: helper routines compute expected values locally and `abort()` if the backend-generated behavior diverges.

## Risks
The string-isolation family is sensitive to embedded zero bytes and to keeping the predicate form synchronized with the value-producing form. The runtime oracle is encoded directly in constants and helper logic, so an incorrect expected value would invalidate the test.

## Test/Build Signals
Execution mode: `dg-do run { target { power10_hw } }`; `dg-do link { target { ! power10_hw } }`. Compiler options: `dg-options "-O1 -mdejagnu-cpu=power10"`. Target gating: `dg-require-effective-target power10_ok`. Runtime success is signaled by falling through to a normal return; any mismatch triggers `abort()` and fails the testcase immediately.
