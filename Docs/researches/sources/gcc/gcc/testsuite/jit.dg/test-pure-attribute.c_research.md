# Research: sources/gcc/gcc/testsuite/jit.dg/test-pure-attribute.c
## Purpose
Checks that marking an imported function as `pure` enables optimizer simplification in a loop-heavy generated function.

## Important APIs/Data Structures
Uses imported `foo(int)` tagged with `GCC_JIT_FN_ATTRIBUTE_PURE`, exported `xxx`, locals `x` and `sum`, and an explicit loop CFG. Optimization is forced to `-O3`.

## Control Flow
`create_code` emits `xxx` that initializes `x = 45` and `sum = 0`, then repeatedly performs a decomposed `x >>= 1` in the loop condition and uses `foo(x) * 2` in the loop body. The emitted code appears intended to stress optimization around pure calls and loop simplification. Verification is assembly-based only.

## Dependencies
Depends on `libgccjit.h` and `harness.h`; target is `x86_64` compile-only.

## Integration Points
This test connects function attributes with aggressive optimizer behavior, visible through final assembly rather than runtime execution.

## Risks
The loop/body structure is subtle and relies on optimizer reasoning to produce the expected shape. Attribute loss or CFG mishandling would change emitted branches.

## Test/Build Signals
The assembler must be created and must not contain `jne`, which the test interprets as evidence that the loop was optimized away.
