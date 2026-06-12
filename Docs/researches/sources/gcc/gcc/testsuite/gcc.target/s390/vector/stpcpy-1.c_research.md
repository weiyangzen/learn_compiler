# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/stpcpy-1.c

## Purpose
This file is a GCC s390 testsuite runtime testcase named `stpcpy-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `run` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down string-copy vectorization and builtin lowering around `stpcpy` on s390. The scenario is shaped by compiler options such as -O3 -mzarch -march=z13. The visible callable surface is my_stpcpy, check, main.

## Important APIs/data structures
- Function definitions in the file: my_stpcpy, check, main.
- Local macro definitions shaping semantics: PAGE_SIZE.
- Direct include dependencies: <stdio.h>, <sys/mman.h>.
- GCC attributes used as part of the contract: aligned, PAGE_SIZE, noinline.
- Builtins used for layout, classification, failure, or arithmetic probing: __builtin_stpcpy, __builtin_abort, __builtin_memcmp, __builtin_memset.

## Control flow
- Execution prepares a narrow set of inputs, invokes the helper under test, and aborts or returns a nonzero code if the observable result diverges.
- Raw source flow-shaping constructs include 8 `for` loop(s), 5 `if` condition(s), 2 `return` site(s).
- Named entry points participating directly in this flow are my_stpcpy, check, main.

## Dependencies
- DejaGNU action and target gating come from `dg-do run` with effective-target requirements s390_vx.
- In-source compiler-option dependencies: -O3 -mzarch -march=z13.
- Source-level include dependencies: <stdio.h>, <sys/mman.h>.
- Local macro definitions that shape the testcase: PAGE_SIZE.
- Attribute and ABI-sensitive behavior depends on GCC honoring: aligned, PAGE_SIZE, noinline.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Builtins like __builtin_stpcpy, __builtin_abort, __builtin_memcmp, __builtin_memset connect the testcase to GCC front-end expansion rules and to hard failure reporting.
- Attribute handling is part of the integration surface through aligned, PAGE_SIZE, noinline.

## Risks
- Runtime coverage is small and hand-picked, so it proves the listed scenarios rather than the full operand space.

## Test/build signals
- Primary harness mode: `dg-do run`.
- In-source build options: -O3 -mzarch -march=z13.
- Effective-target gating: s390_vx.
- The main success signal is successful compilation, linking, or execution under the requested s390 options, with little extra post-processing.
