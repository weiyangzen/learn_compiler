# Research: sources/gcc/gcc/testsuite/gcc.target/s390/tf_to_di-1.c

## Purpose
This file is a GCC s390 testsuite compile-only testcase named `tf_to_di-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. DejaGNU drives it as a `compile` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down 128-bit long-double to signed and unsigned 64-bit integer conversion semantics. The scenario is shaped by compiler options such as -O0 -mlong-double-128. The visible callable surface is check_ll, check_ull, main.

## Important APIs/data structures
- Function definitions in the file: check_ll, check_ull, main.
- Direct include dependencies: <stdio.h>, <stdlib.h>.

## Control flow
- The file keeps control flow shallow so one backend transformation dominates the observable result.
- Raw source flow-shaping constructs include 2 `if` condition(s), 1 `return` site(s).
- Named entry points participating directly in this flow are check_ll, check_ull, main.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O0 -mlong-double-128.
- Source-level include dependencies: <stdio.h>, <stdlib.h>.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.

## Risks
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O0 -mlong-double-128.
- The main success signal is successful compilation, linking, or execution under the requested s390 options, with little extra post-processing.
