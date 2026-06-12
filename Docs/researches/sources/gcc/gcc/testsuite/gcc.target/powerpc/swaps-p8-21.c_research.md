# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/swaps-p8-21.c

## Purpose
Acts as a power8 swap-optimization regression test for `swaps-p8-21.c`, with the source comment emphasizing: The expansion for vector character multiply introduces a vperm operation..

## Important APIs/Data Structures
Defined entry points/helpers: `main`. Notable file-scope data: `r = v * i;` Headers directly named by the file: `altivec.h`.

## Control Flow
Execution centers on `main`, which initializes test inputs, invokes the builtin or helper under test, and aborts on the first mismatch.

## Dependencies
Source-level dependencies come from `altivec.h`. DejaGnu directives constrain execution/compilation via `dg-do compile `; `dg-options "-O2 -mdejagnu-cpu=power8 -maltivec" `; `dg-require-effective-target powerpc_altivec `.

## Integration Points
Runtime variants integrate with the DejaGnu executor through `abort()`, turning any semantic mismatch into a test failure.

## Risks
Negative assembler scans are brittle: harmless instruction scheduling or mnemonic spelling changes can break the test without a semantic regression.

## Test/Build Signals
Harness mode/target gating: `dg-do compile `; `dg-require-effective-target powerpc_altivec `. Key build flags come from `dg-options "-O2 -mdejagnu-cpu=power8 -maltivec" `. Success at runtime means the process returns normally without hitting `abort()`.
