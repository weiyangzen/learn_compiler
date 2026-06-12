# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-strir_p-8.c

## Purpose
Enforce that exactly four dot-form instructions which are properly biased for the target's endianness implement this built-in. Primary operation(s): `vec_strir_p`. This is a compile-only probe whose real oracle is encoded in DejaGnu scan directives rather than observable program output.

## Important APIs/Data Structures
Key builtin/intrinsic calls: `vec_strir_p`. Defined functions: `int main(int argc, char *argv [])`. Important data structures/constants: vector type(s) `unsigned char input1`, `unsigned char input2`, `unsigned char input3`, `unsigned char input4`.

## Control Flow
Execution is organized around `main`. `main` constructs the test scenario, calls helper routines, and turns mismatches into hard failures for the harness. Control flow is mostly straight-line, with the function body serving as a thin wrapper around a single builtin or intrinsic call. There are 4 conditional branch points, typically for result validation, endian selection, or guarded helper paths. `abort()` appears at 5 failure sites, which is how runtime regressions are surfaced.

## Dependencies
Headers: `<altivec.h>`. Harness/target requirements: `dg-options "-mdejagnu-cpu=power10"`. The implementation depends on PowerPC vector builtin declarations from `<altivec.h>` and the backend lowering for the selected ISA level.

## Integration Points
The file is consumed by the GCC DejaGnu testsuite as a target-specific regression test.

## Risks
The string-isolation family is sensitive to embedded zero bytes and to keeping the predicate form synchronized with the value-producing form. The runtime oracle is encoded directly in constants and helper logic, so an incorrect expected value would invalidate the test.

## Test/Build Signals
Execution mode: `dg-do compile`. Compiler options: `dg-options "-mdejagnu-cpu=power10"`. Postconditions: `{ dg-final { scan-assembler-times {\mvstribr\.} 4 { target { be } } } }`; `{ dg-final { scan-assembler-times {\mvstribr\M[^.]} 0 { target { be } } } }`; `{ dg-final { scan-assembler-times {\mvstribl} 0 { target { be } } } }`; `{ dg-final { scan-assembler-times {\mvstribl\.} 4 { target { le } } } }`; `{ dg-final { scan-assembler-times {\mvstribl\M[^.]} 0 { target { le } } } }`; `{ dg-final { scan-assembler-times {\mvstribr} 0 { target { le } } } }`.
