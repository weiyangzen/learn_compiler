# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-ternarylogic-3.c

## Purpose
Tests PowerPC code generation for `vec_all_eq`. Primary operation(s): `vec_all_eq`, `vec_ternarylogic`. This is a runtime self-check that only passes when the program reaches normal return without triggering `abort()`.

## Important APIs/Data Structures
Key builtin/intrinsic calls: `vec_all_eq`, `vec_ternarylogic`. Defined functions: `void doTests00000001(vector unsigned short int a_sources [], vector unsigned short int b_sources [], vector unsigned short int c_sources [])`, `void doTests11100101(vector unsigned short int a_sources [], vector unsigned short int b_sources [], vector unsigned short int c_sources [])`, `void doTests11110011(vector unsigned short int a_sources [], vector unsigned short int b_sources [], vector unsigned short int c_sources [])`, `int main(int argc, short *argv [])`. Important data structures/constants: macro(s) `NumSamples`; vector type(s) `unsigned short a`, `unsigned short b`, `unsigned short c`, `unsigned short int a_sources`, `unsigned short int b_sources`, `unsigned short int c_sources`, `unsigned short intended`, `unsigned short result`.

## Control Flow
Execution is organized around `doTests00000001`, `doTests11100101`, `doTests11110011`, `main`. `main` constructs the test scenario, calls helper routines, and turns mismatches into hard failures for the harness. The source contains 12 loop constructs, used to enumerate sample inputs, vector lanes, or memory iterations before checking results. There are 6 conditional branch points, typically for result validation, endian selection, or guarded helper paths. `abort()` appears at 4 failure sites, which is how runtime regressions are surfaced. The implementation uses 1 explicit `return` statement to hand the computed value back to the harness or caller.

## Dependencies
Headers: `<altivec.h>`. Harness/target requirements: `dg-require-effective-target power10_ok`; `dg-options "-mdejagnu-cpu=power10 -save-temps"`. The implementation depends on PowerPC vector builtin declarations from `<altivec.h>` and the backend lowering for the selected ISA level.

## Integration Points
The file is consumed by the GCC DejaGnu testsuite as a target-specific regression test. At runtime, the only outward signal is pass/fail: helper routines compute expected values locally and `abort()` if the backend-generated behavior diverges.

## Risks
Immediate-driven ternary logic is easy to break with a wrong truth-table encoding or a mismatched scalar oracle. The runtime oracle is encoded directly in constants and helper logic, so an incorrect expected value would invalidate the test.

## Test/Build Signals
Execution mode: `dg-do run { target { power10_hw } }`; `dg-do link { target { ! power10_hw } }`. Compiler options: `dg-options "-mdejagnu-cpu=power10 -save-temps"`. Target gating: `dg-require-effective-target power10_ok`. Postconditions: `{ dg-final { scan-assembler {\mxxeval\M} } }`. Runtime success is signaled by falling through to a normal return; any mismatch triggers `abort()` and fails the testcase immediately.
