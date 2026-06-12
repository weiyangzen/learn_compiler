# Research: sources/gcc/gcc/testsuite/gcc.target/arm/acle/sat_no_smlatb.c

## Purpose
Ensure the smlatb doesn't get generated when reading the Q flag from ACLE. In context, `sources/gcc/gcc/testsuite/gcc.target/arm/acle/sat_no_smlatb.c` is a target-specific acle test for the ARM GCC backend.

## Important APIs/Data Structures
- Defined functions: `foo`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (foo). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 1 assembly-related scans.

## Dependencies
Included headers: `<arm_acle.h>`. Effective-target prerequisites: `arm_dsp`.

## Integration Points
Its main integration point is the ARM backend, especially ABI lowering, ACLE expansion, and target-option gating. The final assertions are integrated through `dg-final` assembly scans, so backend output formatting still matters.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes. Negative assembly scans can break because of benign instruction renaming or newly introduced aliases.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-require-effective-target`: `arm_dsp`.
- `dg-final` checks: 1 parsed directives, including 1 raw scans, 0 counted scans, 1 negative scans, and 0 function-body regex checks.
