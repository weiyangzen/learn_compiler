# Research: sources/gcc/gcc/testsuite/gcc.target/arm/acle/data-intrinsics-assembly.c

## Purpose
Test the ACLE data intrinsics get expanded to the correct instructions on a specific architecture. In context, `sources/gcc/gcc/testsuite/gcc.target/arm/acle/data-intrinsics-assembly.c` is a target-specific acle test for the ARM GCC backend.

## Important APIs/Data Structures
- Defined functions: `test_clz, test_clzl, test_cls, test_clsl, test_rev, test_revl, test_revll, test_ror, test_rorl, test_revsh, and 10 more`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (test_clz, test_clzl, test_cls, test_clsl, test_rev, test_revl, test_revll, test_ror, and 12 more). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 0 assembly-related scans.

## Dependencies
Included headers: `"arm_acle.h"`. Option bundles injected by the testsuite: `arm_arch_v6_arm`. Effective-target prerequisites: `arm_softfp_ok, arm_arch_v6_arm_ok`.

## Integration Points
Its main integration point is the ARM backend, especially ABI lowering, ACLE expansion, and target-option gating. It also composes with local testsuite helpers such as `"arm_acle.h"`. Function-body regex checks tie it to the testsuite's assembly normalization helpers, not just raw text scanning.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `assemble`.
- `dg-add-options`: `arm_arch_v6_arm`.
- `dg-require-effective-target`: `arm_softfp_ok, arm_arch_v6_arm_ok`.
- `dg-final` checks: 1 parsed directives, including 0 raw scans, 0 counted scans, 0 negative scans, and 1 function-body regex checks.
