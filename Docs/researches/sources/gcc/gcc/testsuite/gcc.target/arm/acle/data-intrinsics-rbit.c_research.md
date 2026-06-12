# Research: sources/gcc/gcc/testsuite/gcc.target/arm/acle/data-intrinsics-rbit.c

## Purpose
Test the ACLE data intrinsics existence for specific instruction. In context, `sources/gcc/gcc/testsuite/gcc.target/arm/acle/data-intrinsics-rbit.c` is a target-specific acle test for the ARM GCC backend.

## Important APIs/Data Structures
- Defined functions: `test_rbit, test_rbitl, test_rbitll, test_rbit_mem, test_rbitl_mem, test_rbitll_mem, main`.

## Control Flow
The test has an execution path rather than only a compile pass. It enters `main` and then runs straight-line helper logic before signaling success via normal return or failure via the local harness.

## Dependencies
Included headers: `"arm_acle.h"`. Option bundles injected by the testsuite: `arm_arch_v6t2`. Effective-target prerequisites: `arm_arch_v6t2_hw`.

## Integration Points
Its main integration point is the ARM backend, especially ABI lowering, ACLE expansion, and target-option gating. It also composes with local testsuite helpers such as `"arm_acle.h"`. Function-body regex checks tie it to the testsuite's assembly normalization helpers, not just raw text scanning.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `run`.
- `dg-add-options`: `arm_arch_v6t2`.
- `dg-require-effective-target`: `arm_arch_v6t2_hw`.
- `dg-final` checks: 1 parsed directives, including 0 raw scans, 0 counted scans, 0 negative scans, and 1 function-body regex checks.
