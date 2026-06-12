# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-strir-9.c

## Purpose
Though two built-in functions are called, the implementation should use a single instruction to implement both and should convert tail recursion to iteration with two copies of the "loop body" when compiled with -O2 or -O3. Primary operation(s): `vec_strir`, `vec_strir_p`. This is a compile-only probe whose real oracle is encoded in DejaGnu scan directives rather than observable program output.

## Important APIs/Data Structures
Key builtin/intrinsic calls: `vec_strir`, `vec_strir_p`. Defined functions: `vector unsigned char doString(vector unsigned char *vp)`. Important data structures/constants: vector type(s) `unsigned char`, `unsigned char
doString`, `unsigned char result`.

## Control Flow
Execution is organized around `doString`. Control flow is mostly straight-line, with the function body serving as a thin wrapper around a single builtin or intrinsic call. There are 2 conditional branch points, typically for result validation, endian selection, or guarded helper paths. For compile-only coverage, correctness is enforced by DejaGnu `dg-final` scans instead of by runtime assertions. The implementation uses 2 explicit `return` statements to hand the computed value back to the harness or caller.

## Dependencies
Headers: `<altivec.h>`. Harness/target requirements: `dg-options "-O2 -mdejagnu-cpu=power10"`. The implementation depends on PowerPC vector builtin declarations from `<altivec.h>` and the backend lowering for the selected ISA level.

## Integration Points
The file is consumed by the GCC DejaGnu testsuite as a target-specific regression test.

## Risks
The string-isolation family is sensitive to embedded zero bytes and to keeping the predicate form synchronized with the value-producing form.

## Test/Build Signals
Execution mode: `dg-do compile`. Compiler options: `dg-options "-O2 -mdejagnu-cpu=power10"`. Postconditions: `{ dg-final { scan-assembler-times {\mvstribr\.} 2 { target { be } } } }`; `{ dg-final { scan-assembler-times {\mvstribr\M[^.]} 0 { target { be } } } }`; `{ dg-final { scan-assembler-times {\mvstribl} 0 { target { be } } } }`; `{ dg-final { scan-assembler-times {\mvstribl\.} 2 { target { le } } } }`; `{ dg-final { scan-assembler-times {\mvstribl\M[^.]} 0 { target { le } } } }`; `{ dg-final { scan-assembler-times {\mvstribr} 0 { target { le } } } }`.
