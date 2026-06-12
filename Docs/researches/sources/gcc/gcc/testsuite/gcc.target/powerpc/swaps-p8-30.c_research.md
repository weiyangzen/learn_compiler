# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/swaps-p8-30.c

## Purpose
Acts as a power8 swap-optimization regression test for `swaps-p8-30.c`, with the source comment emphasizing: Previous versions of this test required that the assembler does not.

## Important APIs/Data Structures
Defined entry points/helpers: `foo`, `foo1`, `fill_local`, `foo2`, `foo3`, `foo4`, `baz`, `copy_local`, `baz1`, `baz2`. Notable file-scope data: `x = y;			/* Remove 2 redundant swaps here.  */` `*vp = x;			/* Remove 2 redundant swaps here.  */` `x = arg;			/* Remove 1 swap and use stvx.  */` `x = *arg;			/* Remove 2 redundant swaps.  */` Headers directly named by the file: `altivec.h`.

## Control Flow
Execution centers on `main`, which initializes test inputs, invokes the builtin or helper under test, and aborts on the first mismatch. The dominant dynamic work is a bounded loop over arrays or vector lanes followed by mismatch checks.

## Dependencies
Source-level dependencies come from `altivec.h`. DejaGnu directives constrain execution/compilation via `dg-do compile `; `dg-options "-mdejagnu-cpu=power8 -mvsx -O3 " `; `dg-require-effective-target powerpc_vsx `.

## Integration Points
Runtime variants integrate with the DejaGnu executor through `abort()`, turning any semantic mismatch into a test failure.

## Risks
The main risk is target specificity: the test only has value when the selected PowerPC subtarget exposes the intended builtin, ABI rule, or optimizer pattern.

## Test/Build Signals
Harness mode/target gating: `dg-do compile `; `dg-require-effective-target powerpc_vsx `. Key build flags come from `dg-options "-mdejagnu-cpu=power8 -mvsx -O3 " `. Success at runtime means the process returns normally without hitting `abort()`.
