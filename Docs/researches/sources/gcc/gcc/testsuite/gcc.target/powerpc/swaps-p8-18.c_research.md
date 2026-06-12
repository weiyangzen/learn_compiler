# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/swaps-p8-18.c

## Purpose
Acts as a power8 swap-optimization regression test for `swaps-p8-18.c`, with the source comment emphasizing: This is a test for a specific convert-splat permute removal..

## Important APIs/Data Structures
Defined entry points/helpers: `main`, `compute`. Notable file-scope data: `w = 0.0;` `x = X++;` `y = Y;` `Z[i] = w;`

## Control Flow
Execution centers on `main`, which exists primarily to trigger compilation/linking of the tested construct.

## Dependencies
DejaGnu directives constrain execution/compilation via `dg-do compile `; `dg-options "-mdejagnu-cpu=power8 -mvsx -O3" `; `dg-require-effective-target powerpc_vsx `.

## Integration Points
The file integrates mainly as a single-purpose testsuite input consumed by GCC and the DejaGnu harness.

## Risks
Negative assembler scans are brittle: harmless instruction scheduling or mnemonic spelling changes can break the test without a semantic regression.

## Test/Build Signals
Harness mode/target gating: `dg-do compile `; `dg-require-effective-target powerpc_vsx `. Key build flags come from `dg-options "-mdejagnu-cpu=power8 -mvsx -O3" `.
