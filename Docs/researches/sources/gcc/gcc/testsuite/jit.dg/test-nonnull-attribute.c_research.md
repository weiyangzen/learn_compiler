# Research: sources/gcc/gcc/testsuite/jit.dg/test-nonnull-attribute.c
## Purpose
Verifies that adding a `nonnull(1)` attribute to a generated function enables the optimizer to eliminate a null-check branch.

## Important APIs/Data Structures
Uses `gcc_jit_function_add_integer_array_attribute` with `GCC_JIT_FN_ATTRIBUTE_NONNULL` on exported function `t(int *a)`. The generated CFG contains explicit `if_cond`, `if_body`, and `after_if` blocks to make removal observable.

## Control Flow
`set_options` forces `-O2`. `create_code` builds a function that explicitly checks `a == NULL`, returns `-1` in one block, and dereferences `*a` in the other block, while also marking argument 1 as nonnull. The test compiles to assembler only.

## Dependencies
Depends on `libgccjit.h` and `harness.h`; target is limited to `x86_64`.

## Integration Points
This file tests interaction between front-end function attributes and backend CFG simplification, with no runtime execution path.

## Risks
If the nonnull attribute is not attached correctly, the defensive null branch remains. If optimization assumptions change, the emitted assembly may differ even if semantics remain correct.

## Test/Build Signals
The assembler must be produced and must not contain the null-test instruction pattern or the literal `-1`, indicating the null path was optimized away.
