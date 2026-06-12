# Research: sources/gcc/gcc/testsuite/jit.dg/test-accessing-struct.c

## Purpose
This runtime test checks that libgccjit can create a plain struct type, read two fields, multiply them, and store the result into another field.

## Important APIs/Data Structures
- Native reference `struct foo { int x; int y; int z; }`.
- JIT field/type builders for a mirrored `foo` struct.
- Generated exported function `test_access(struct foo *f)`.
- `verify_code` obtains the symbol and inspects the updated native struct.

## Control Flow
- `create_code` builds the struct, parameter, multiplication expression, and assignment to `f->z`.
- `verify_code` initializes `x`, `y`, and `z`, invokes the generated code, then checks that `z == 35`.

## Dependencies
- Depends on libgccjit field and struct APIs plus `harness.h`.
- Uses the host C struct definition as the ABI reference.

## Integration Points
- Serves as the basic struct-field access counterpart to the bitfield and union tests.
- Validates that JIT-created aggregate types interoperate with native layout.

## Risks
- If layout handling regresses, the code may compile but write the wrong offset.
- The test covers only simple integer fields and a single pointer parameter.

## Test/Build Signals
- Runtime assertion on the updated `z` field is the pass signal.
- Successful symbol lookup from `gcc_jit_result_get_code` is also explicitly checked.
