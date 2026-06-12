# Research: sources/gcc/gcc/testsuite/jit.dg/test-compound-assignment.c

## Purpose
This runtime testcase verifies aggregate assignment for both structs and unions in libgccjit, ensuring whole-object copy semantics work for generated locals and return values.

## Important APIs/Data Structures
- Native `struct assignable_struct` and `union assignable_union`.
- Helper `make_type` constructs either a struct or union JIT type from the same fields.
- Helper `make_function` emits functions that copy parameter `x` into local `y`, then into local `z`, and return `z`.
- Separate verifiers check integer, char, and float content for both aggregate kinds.

## Control Flow
- `create_code` emits two exported functions: one for struct assignment and one for union assignment.
- `verify_code` resolves each symbol, prepares native aggregate values, calls the generated function, and validates returned contents.

## Dependencies
- Depends on libgccjit aggregate types, local variables, assignments, and `harness.h`.
- Uses native C aggregate definitions as the ABI reference.

## Integration Points
- Exercises whole-aggregate copy semantics rather than field-by-field manipulation.
- Important for languages or code generators that rely on value semantics for structs/unions.

## Risks
- Union verification necessarily checks one active member at a time; it cannot prove all overlay cases simultaneously.
- Aggregate return conventions are ABI-sensitive and can be a source of target-specific bugs.

## Test/Build Signals
- Runtime equality of returned aggregate contents is the pass signal.
- Separate checks for struct and union make failures easier to localize.
