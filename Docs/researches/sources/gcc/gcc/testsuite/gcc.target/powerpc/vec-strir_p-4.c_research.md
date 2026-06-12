# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-strir_p-4.c

## Purpose
Vector string isolate right-justified on array of unsigned short. Primary operation(s): `vec_strir_p`. This is a compile-only probe whose real oracle is encoded in DejaGnu scan directives rather than observable program output.

## Important APIs/Data Structures
Key builtin/intrinsic calls: `vec_strir_p`. Defined functions: `int sirj_p(vector unsigned short arg)`. Important data structures/constants: vector type(s) `unsigned short arg`.

## Control Flow
Execution is organized around `sirj_p`. Control flow is mostly straight-line, with the function body serving as a thin wrapper around a single builtin or intrinsic call. `abort()` appears at 1 failure site, which is how runtime regressions are surfaced. The implementation uses 1 explicit `return` statement to hand the computed value back to the harness or caller.

## Dependencies
Headers: `<altivec.h>`. Harness/target requirements: `dg-options "-mdejagnu-cpu=power10"`. The implementation depends on PowerPC vector builtin declarations from `<altivec.h>` and the backend lowering for the selected ISA level.

## Integration Points
The file is consumed by the GCC DejaGnu testsuite as a target-specific regression test.

## Risks
The string-isolation family is sensitive to embedded zero bytes and to keeping the predicate form synchronized with the value-producing form. The runtime oracle is encoded directly in constants and helper logic, so an incorrect expected value would invalidate the test.

## Test/Build Signals
Execution mode: `dg-do compile`. Compiler options: `dg-options "-mdejagnu-cpu=power10"`. Postconditions: `{ dg-final { scan-assembler-times {\mvstrihr\.} 1 { target { be } } } }`; `{ dg-final { scan-assembler-times {\mvstrihr\M[^.]} 0 { target { be } } } }`; `{ dg-final { scan-assembler-times {\mvstrihl} 0 { target { be } } } }`; `{ dg-final { scan-assembler-times {\mvstrihl\.} 1 { target { le } } } }`; `{ dg-final { scan-assembler-times {\mvstrihl\M[^.]} 0 { target { le } } } }`; `{ dg-final { scan-assembler-times {\mvstrihr} 0 { target { le } } } }`.
