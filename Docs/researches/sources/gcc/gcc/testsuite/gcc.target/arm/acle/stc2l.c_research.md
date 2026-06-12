# Research: sources/gcc/gcc/testsuite/gcc.target/arm/acle/stc2l.c

## Purpose
Test the stc2l ACLE intrinsic. In context, `sources/gcc/gcc/testsuite/gcc.target/arm/acle/stc2l.c` is a target-specific acle test for the ARM GCC backend.

## Important APIs/Data Structures
- Defined functions: `test_stc2l`.
- Builtins or intrinsics under test: `__arm_stc2l`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (test_stc2l). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 2 assembly-related scans.

## Dependencies
Included headers: `"arm_acle.h"`. Direct compile options: `"-save-temps"`. Effective-target prerequisites: `arm_coproc2_ok`.

## Integration Points
Its main integration point is the ARM backend, especially ABI lowering, ACLE expansion, and target-option gating. It also composes with local testsuite helpers such as `"arm_acle.h"`. The final assertions are integrated through `dg-final` assembly scans, so backend output formatting still matters.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `assemble`.
- `dg-options`: `"-save-temps"`.
- `dg-require-effective-target`: `arm_coproc2_ok`.
- `dg-final` checks: 2 parsed directives, including 2 raw scans, 0 counted scans, 0 negative scans, and 0 function-body regex checks.
