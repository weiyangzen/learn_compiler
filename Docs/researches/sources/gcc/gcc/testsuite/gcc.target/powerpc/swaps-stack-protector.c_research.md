# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/swaps-stack-protector.c

## Purpose
Acts as a power8 swap optimization with stack protector regression test for `swaps-stack-protector.c`, with the source comment emphasizing: PR78695: This code used to ICE in rs6000.c:find_alignment_op because.

## Important APIs/Data Structures
Defined entry points/helpers: `b`. Notable file-scope data: `f = 1;` `*d++ = *e++;`

## Control Flow
The control flow is intentionally shallow so that a single code pattern reaches the targeted GCC optimization or backend expansion path.

## Dependencies
DejaGnu directives constrain execution/compilation via `dg-do compile `; `dg-options "-fstack-protector -O3 -std=gnu17" `.

## Integration Points
The file integrates mainly as a single-purpose testsuite input consumed by GCC and the DejaGnu harness.

## Risks
The main risk is target specificity: the test only has value when the selected PowerPC subtarget exposes the intended builtin, ABI rule, or optimizer pattern.

## Test/Build Signals
Harness mode/target gating: `dg-do compile `. Key build flags come from `dg-options "-fstack-protector -O3 -std=gnu17" `.
