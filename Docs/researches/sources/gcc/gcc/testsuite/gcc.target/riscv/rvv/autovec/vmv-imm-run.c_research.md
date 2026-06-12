# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vmv-imm-run.c

## Purpose
This runtime test verifies semantic correctness of every constant-fill helper emitted from `vmv-imm-template.h`, ensuring the generated loops store the exact broadcast value for all elements.

## Important APIs/Data Structures
Important local APIs are the `TEST_POS` and `TEST_NEG` macros plus the externally provided `vmv_*`/`vmv_m*` helpers from `vmv-imm-template.h`. The primary data structure is a stack array of `SZ` elements per test case, validated with `assert` after each fill call.

## Control Flow
The runtime test allocates arrays, invokes every generated broadcast helper, and asserts that all `SZ` elements hold the expected constant. Control flow is a linear sequence of macro-expanded test blocks, each with a post-call verification loop.

## Dependencies
Local includes: `vmv-imm-template.h` System headers used here: `stdint-gcc.h`, `assert.h` Primary test options: `-std=c99 -fno-vect-cost-model -mrvv-vector-bits=scalable -fno-builtin`

## Integration Points
This file integrates with `vmv-imm-template.h`, which supplies the actual fill helpers. The compile-only wrappers feed assembler pattern checks, while `vmv-imm-run.c` provides end-to-end semantic validation of the same generated functions.

## Risks
Main risks are backend instruction-selection regressions, cost-model changes that alter whether vectorization is considered profitable, and fragile assembler-count expectations when surrounding optimization pipelines change. The template-based broadcast tests additionally depend on immediate-range handling, so regressions can show up as a silent shift from `vmv.v.i` to `vmv.v.x` or vice versa even when runtime semantics stay correct.

## Test/Build Signals
Test mode is `run`. No `dg-final` directives appear in this file; its role is to supply reusable definitions to other tests.
