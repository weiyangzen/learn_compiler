# Research: sources/gcc/gcc/testsuite/gcc.target/arm/acle/crc32cw.c

## Purpose
Test the crc32cw ACLE intrinsic. In context, `sources/gcc/gcc/testsuite/gcc.target/arm/acle/crc32cw.c` is a target-specific acle test for the ARM GCC backend.

## Important APIs/Data Structures
- Defined functions: `test_crc32cw`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (test_crc32cw). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 1 assembly-related scans.

## Dependencies
Included headers: `"arm_acle.h"`. Direct compile options: `"-save-temps -O0"`. Option bundles injected by the testsuite: `arm_crc`. Effective-target prerequisites: `arm_crc_ok`.

## Integration Points
Its main integration point is the ARM backend, especially ABI lowering, ACLE expansion, and target-option gating. It also composes with local testsuite helpers such as `"arm_acle.h"`. The final assertions are integrated through `dg-final` assembly scans, so backend output formatting still matters.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `assemble`.
- `dg-options`: `"-save-temps -O0"`.
- `dg-add-options`: `arm_crc`.
- `dg-require-effective-target`: `arm_crc_ok`.
- `dg-final` checks: 1 parsed directives, including 1 raw scans, 0 counted scans, 0 negative scans, and 0 function-body regex checks.
