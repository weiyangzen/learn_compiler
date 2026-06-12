# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/ti_math2.c

## Purpose
Acts as a 128-bit integer math codegen test for `ti_math2.c`, with the source comment emphasizing: Do a simple add/sub to make sure carry is happening between the dwords.

## Important APIs/Data Structures
Key builtins/intrinsics: `__builtin_abort`. Defined entry points/helpers: `create_128`, `most_sig`, `least_sig`, `add_128`, `sub_128`, `main`. Notable file-scope data: `u.s.l1 = least_sig;` `u.s.l2 = most_sig;` `u.s.l1 = most_sig;` `u.s.l2 = least_sig;`

## Control Flow
Execution centers on `main`, which initializes test inputs, invokes the builtin or helper under test, and aborts on the first mismatch.

## Dependencies
DejaGnu directives constrain execution/compilation via `dg-options "-O2 -fno-inline" `.

## Integration Points
The source reaches GCC target builtins/intrinsics directly, so frontend headers, builtin expansion, and PowerPC machine descriptions all participate. Runtime variants integrate with the DejaGnu executor through `abort()`, turning any semantic mismatch into a test failure.

## Risks
The main risk is target specificity: the test only has value when the selected PowerPC subtarget exposes the intended builtin, ABI rule, or optimizer pattern.

## Test/Build Signals
Key build flags come from `dg-options "-O2 -fno-inline" `. Success at runtime means the process returns normally without hitting `abort()`.
