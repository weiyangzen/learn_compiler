# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/long-double-wfmaxb-2.c

## Purpose
This file is a GCC s390 testsuite compile-only testcase named `long-double-wfmaxb-2.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down instruction selection for z14 long-double arithmetic helper kernels. The scenario is shaped by compiler options such as -O3 -march=z14 -mzarch -mvx-long-double-fma. The visible callable surface is n.

## Important APIs/data structures
- Function definitions in the file: n.
- File-scope objects, TLS variables, or fixtures: m, i, j.

## Control flow
- The file keeps control flow shallow so one backend transformation dominates the observable result.
- Raw source flow-shaping constructs include 1 `while` loop(s).
- Named entry points participating directly in this flow are n.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -march=z14 -mzarch -mvx-long-double-fma.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.

## Risks
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O3 -march=z14 -mzarch -mvx-long-double-fma.
- The main success signal is successful compilation, linking, or execution under the requested s390 options, with little extra post-processing.
