# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vmv-imm-template.h

## Purpose
This header provides the canonical constant-fill loop bodies used by the `vmv-imm` tests to check when GCC can use vector-immediate broadcasts versus scalar-fed broadcasts.

## Important APIs/Data Structures
Important APIs are `VMV_POS`, `VMV_NEG`, and the `TEST_ALL()` expansion. Together they define `noipa` array-fill helpers named `vmv_<value>` and `vmv_m<value>` over signed and unsigned integer element types, which are then reused by both compile-only and runtime wrappers.

## Control Flow
This header defines the actual loop bodies. Each macro emits a `noipa` helper that writes a constant into every element of an array, preserving a simple canonical loop that the autovectorizer can translate into vector-immediate broadcast or scalar-broadcast forms.

## Dependencies
No local quoted includes appear in this file. System headers used here: `stdint-gcc.h`

## Integration Points
The file integrates into the GCC DejaGnu testsuite as a single compile-only or run test. Its macro matrix broadens coverage across element widths and vector lengths while the `dg-final` directives connect the source pattern to a precise backend code-generation contract.

## Risks
Main risks are backend instruction-selection regressions, cost-model changes that alter whether vectorization is considered profitable, and fragile assembler-count expectations when surrounding optimization pipelines change. The template-based broadcast tests additionally depend on immediate-range handling, so regressions can show up as a silent shift from `vmv.v.i` to `vmv.v.x` or vice versa even when runtime semantics stay correct.

## Test/Build Signals
Test mode is `compile`. No `dg-final` directives appear in this file; its role is to supply reusable definitions to other tests.
