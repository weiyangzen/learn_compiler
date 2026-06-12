# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vhsub.c

## Purpose
This file parameterizes the shared binary vector-operation harness for `vhsub`. It supplies expected per-lane outputs for the enabled element widths and lets the template execute both narrow and `q` forms against the common reference buffers.

## Important APIs/Data Structures
Important APIs are `INSN_NAME`, `TEST_MSG`, the `expected` vectors, and the include template `binary_op_no64.inc`. The expected arrays are organized by element type and width, which is the main data structure the generic checker consumes.

## Control Flow
Local control flow is mostly declarative. The file defines the expectations, then `binary_op_no64.inc` expands into the actual test body that loads standard buffers, calls the intrinsic family, stores results, and runs the comparisons. Because this is the `no64` template, 64-bit integer vector variants are intentionally absent from the generated execution path.

## Dependencies
Dependencies are `arm_neon.h`, `arm-neon-ref.h`, `compute-ref-data.h`, and `binary_op_no64.inc`. Feature flags such as `HAS_FLOAT_VARIANT` or `HAS_FLOAT16_VARIANT`, when present, determine which floating-point cases the template adds.

## Integration Points
These files integrate with the generic AdvSIMD reference-harness layer. The file-specific role is to define the semantic expectation matrix while the included template owns the reusable load/execute/store/check pipeline.

## Risks
The template indirection means a harness regression could affect many files at once. These tests focus on functional outputs from standard buffers and do not assert anything about emitted instructions or alternate operand arrangements.

## Test/Build Signals
File provides harness logic whose pass/fail behavior is determined by the surrounding DejaGnu runtime. The execution harness is partially supplied by `binary_op_no64.inc`.
