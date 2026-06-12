# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/swar_to_vec_cmp.c

## Purpose
This file is an AArch64 backend test for `swar_to_vec_cmp` in the GCC testsuite. It captures a specific code-generation, ABI, or runtime contract that the AArch64 port must continue to satisfy.

## Important APIs/Data Structures
Test macros/templates: `VECTORIZED_PACKED_CMP` Locally defined macros: `VECTORIZED_PACKED_CMP` Visible vector/scalar types: `uint8_t`, `uint16_t`, `uint32_t` Locally defined entry points/helpers: `packed_cmp_8_8`, `packed_cmp_8_16`, `packed_cmp_16_16`, `packed_cmp_8_32`, `packed_cmp_16_32`, `packed_cmp_32_32` Notable file-scope objects: `uint8_t`, `uint16_t`, `uint32_t`

## Control Flow
The file primarily exists to compile under specific AArch64 options and then let DejaGnu scan the resulting assembly. The C control flow is intentionally lightweight because the point is to steer the compiler into a recognizable backend pattern, not to build a large functional program. Named functions involved in that flow include `packed_cmp_8_8`, `packed_cmp_8_16`, `packed_cmp_16_16`, `packed_cmp_8_32`, `packed_cmp_16_32`, `packed_cmp_32_32`. Macro expansion is part of the control path through `VECTORIZED_PACKED_CMP`, which lets one source exercise many type or opcode variants without hand-writing every wrapper.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks.

## Integration Points
Its main integration point with the backend is the final assembler scan, which checks whether pattern recognition, instruction selection, and sometimes CFI emission matched the expected backend contract.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression.

## Test/Build Signals
Harness directives: `dg-do compile`; `dg-options "-O2 -ftree-vectorize"`; `dg-final { scan-assembler {\tcmlt\t} }`; `dg-final { scan-assembler-not {\tushr\t} }`; `dg-final { scan-assembler-not {\tshl\t} }`; `dg-final { scan-assembler-not {\tmul\t} }`. Code-level signal comes from the presence of `packed_cmp_8_8`, `packed_cmp_8_16`, `packed_cmp_16_16`, `packed_cmp_8_32`, `packed_cmp_16_32`, `packed_cmp_32_32`, which is where the backend pattern or runtime expectation is exercised. Inline comments further document expected behavior, for example: `8-bit SWAR tests.` | `16-bit SWAR tests.` | `32-bit SWAR tests.`.
