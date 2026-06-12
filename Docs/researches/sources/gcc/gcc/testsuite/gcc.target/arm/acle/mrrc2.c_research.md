# Research: sources/gcc/gcc/testsuite/gcc.target/arm/acle/mrrc2.c

## Purpose
Test the mrrc2 ACLE intrinsic. In context, `sources/gcc/gcc/testsuite/gcc.target/arm/acle/mrrc2.c` is a target-specific acle test for the ARM GCC backend.

## Important APIs/Data Structures
- Defined functions: `test_mrrc2, test_mrrc2_pr121464`.
- Builtins or intrinsics under test: `__arm_mrrc2`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (test_mrrc2, test_mrrc2_pr121464). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 0 assembly-related scans.

## Dependencies
Included headers: `"arm_acle.h"`. Direct compile options: `"-save-temps"`. Effective-target prerequisites: `arm_coproc4_ok`.

## Integration Points
Its main integration point is the ARM backend, especially ABI lowering, ACLE expansion, and target-option gating. It also composes with local testsuite helpers such as `"arm_acle.h"`. Function-body regex checks tie it to the testsuite's assembly normalization helpers, not just raw text scanning.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `assemble`.
- `dg-options`: `"-save-temps"`.
- `dg-require-effective-target`: `arm_coproc4_ok`.
- `dg-final` checks: 1 parsed directives, including 0 raw scans, 0 counted scans, 0 negative scans, and 1 function-body regex checks.
