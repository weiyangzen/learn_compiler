# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/long-double-vec-duplicate.c

## Purpose
This file is a GCC s390 testsuite compile-only testcase named `long-double-vec-duplicate.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down vector duplicate formation for long-double lanes. The scenario is shaped by compiler options such as -O3 -funroll-loops -march=z14 -mtune=z14. The visible callable surface is e.

## Important APIs/data structures
- Function definitions in the file: e.
- File-scope objects, TLS variables, or fixtures: b, c, d.

## Control flow
- The file keeps control flow shallow so one backend transformation dominates the observable result.
- Raw source flow-shaping constructs include 1 `while` loop(s).
- Named entry points participating directly in this flow are e.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -funroll-loops -march=z14 -mtune=z14.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.

## Risks
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O3 -funroll-loops -march=z14 -mtune=z14.
- The main success signal is successful compilation, linking, or execution under the requested s390 options, with little extra post-processing.
