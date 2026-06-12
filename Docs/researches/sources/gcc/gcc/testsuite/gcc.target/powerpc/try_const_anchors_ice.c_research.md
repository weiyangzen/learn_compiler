# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/try_const_anchors_ice.c

## Purpose
Acts as a ice regression test for `try_const_anchors_ice.c`, with the source comment emphasizing: __builtin_stack_restore could generates {[%1:DI]=0;} in BLK mode,.

## Important APIs/Data Structures
Key builtins/intrinsics: `__builtin_stack_restore`, `__builtin_stack_save`. Defined entry points/helpers: `foo`. Notable file-scope data: `char c = val;`

## Control Flow
The control flow is intentionally shallow so that a single code pattern reaches the targeted GCC optimization or backend expansion path.

## Dependencies
DejaGnu directives constrain execution/compilation via `dg-do compile `; `dg-options "-O2" `.

## Integration Points
The source reaches GCC target builtins/intrinsics directly, so frontend headers, builtin expansion, and PowerPC machine descriptions all participate.

## Risks
The main risk is target specificity: the test only has value when the selected PowerPC subtarget exposes the intended builtin, ABI rule, or optimizer pattern.

## Test/Build Signals
Harness mode/target gating: `dg-do compile `. Key build flags come from `dg-options "-O2" `.
