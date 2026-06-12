# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/long-double-vx-macro-off-on.c

## Purpose
This file is a GCC s390 testsuite compile-only testcase named `long-double-vx-macro-off-on.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down whether `__LONG_DOUBLE_VX__` tracks `#pragma GCC target` changes in vector long-double availability. The scenario is shaped by compiler options such as -march=z14 -mzarch.

## Important APIs/data structures
- Per-function target strings exercised directly in source: arch=zEC12.

## Control flow
- The file keeps control flow shallow so one backend transformation dominates the observable result.
- Stateful pragma scopes or option stacks appear through arch=zEC12.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements target_attribute.
- In-source compiler-option dependencies: -march=z14 -mzarch.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.

## Risks
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -march=z14 -mzarch.
- Effective-target gating: target_attribute.
- The main success signal is successful compilation, linking, or execution under the requested s390 options, with little extra post-processing.
