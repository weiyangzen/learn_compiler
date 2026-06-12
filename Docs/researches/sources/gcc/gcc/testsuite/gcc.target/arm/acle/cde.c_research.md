# Research: sources/gcc/gcc/testsuite/gcc.target/arm/acle/cde.c

## Purpose
These are the scalar intrinsics. uint32_t __arm_cx1(int coproc, uint32_t imm); uint32_t __arm_cx1a(int coproc, uint32_t acc, uint32_t imm); uint32_t __arm_cx2(int coproc, uint32_t n, uint32_t imm); uint32_t __arm_cx2a(int coproc, uint32_t acc, uint32_t n, uint32_t imm); uint32_t __arm_cx3(int coproc, uint32_t n, uint32_t m, uint32_t imm); uint32_t __arm_cx3a(int coproc, uint32_t acc, uint32_t n, uint32_t m, uint32_t imm); uint64_t __arm_cx1d(int coproc, uint32_t imm); uint64_t __arm_cx1da(int coproc, uint64_t acc, uint32_t imm); uint64_t __arm_cx2d(int coproc, uint32_t n, uint32_t imm); uint64_t __arm_cx2da(int coproc, uint64_t acc, uint32_t n, uint32_t imm); uint64_t __arm_cx3d(int coproc, uint32_t n, uint32_t m, uint32_t imm); uint64_t __arm_cx3da(int coproc, uint64_t acc, uint32_t n, uint32_t m, uint32_t imm);. In context, `sources/gcc/gcc/testsuite/gcc.target/arm/acle/cde.c` is a target-specific acle test for the ARM GCC backend.

## Important APIs/Data Structures
- Defined functions: `TEST_CDE_SCALAR_INTRINSIC, test_cde2, test_cdedi2`.
- Preprocessor macros: `TEST_CDE_SCALAR_INTRINSIC`.
- Builtins or intrinsics under test: `__arm_cx1, __arm_cx1a, __arm_cx2, __arm_cx2a, __arm_cx3, __arm_cx3a, __arm_cx1d, __arm_cx1da, __arm_cx2d, __arm_cx2da, __arm_cx3d, __arm_cx3da`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (TEST_CDE_SCALAR_INTRINSIC, test_cde2, test_cdedi2). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 13 assembly-related scans.

## Dependencies
Included headers: `"arm_cde.h"`. Option bundles injected by the testsuite: `arm_v8m_main_cde`. Effective-target prerequisites: `arm_v8m_main_cde_ok`. Skip conditions: `"Require optimsation to compile DCE tests" { *-*-* } { "-O0" } { "" }`.

## Integration Points
Its main integration point is the ARM backend, especially ABI lowering, ACLE expansion, and target-option gating. It also composes with local testsuite helpers such as `"arm_cde.h"`. Function-body regex checks tie it to the testsuite's assembly normalization helpers, not just raw text scanning.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-add-options`: `arm_v8m_main_cde`.
- `dg-require-effective-target`: `arm_v8m_main_cde_ok`.
- `dg-skip-if`: `"Require optimsation to compile DCE tests" { *-*-* } { "-O0" } { "" }`.
- `dg-final` checks: 13 parsed directives, including 13 raw scans, 13 counted scans, 0 negative scans, and 1 function-body regex checks.
