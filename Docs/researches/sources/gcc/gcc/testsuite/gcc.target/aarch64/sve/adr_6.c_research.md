# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/adr_6.c

## Purpose
GCC SVE test that validates either code generation, diagnostics, or runtime behavior for the specific source construct in this file.

## Important APIs/Data Structures
- Macros/template machinery: TEST_OP_IMM, TEST_OP, TEST_TYPE.
- Key attributes: vector_size(SIZE.

## Control Flow
- Control flow is minimal and mostly linear, because the file exists to isolate a single intrinsic expansion, diagnostic, or optimization case.
- After parsing and optimization, DejaGnu inspects emitted assembly or normalized function bodies to confirm the expected instruction selection and to reject forbidden fallback sequences.

## Dependencies
- Includes: stdint.h.
- DejaGnu contract: dg-options "-O -msve-vector-bits=2048 -save-temps".
- The test constrains vector length with `-msve-vector-bits=2048` to make code generation deterministic.

## Integration Points
- Integrates with the GCC testsuite post-processing stage that scans emitted assembly for required and forbidden instruction patterns.

## Risks
- Assembly-pattern assertions are brittle: harmless instruction scheduling, renaming, or peephole changes can require test updates even when semantics stay correct.

## Test/Build Signals
- Primary mode: `assemble { target aarch64_asm_sve_ok`.
- Build flags: `-O -msve-vector-bits=2048 -save-temps`.
- Assembler signals checked: `add z[0-9]+\.b,`; `lsl z[0-9]+\.b,`; `adr z[0-9]+\.s, \[z[0-9]+\.s, z[0-9]+\.s, lsl #?1\]`; `adr z[0-9]+\.s, \[z[0-9]+\.s, z[0-9]+\.s, lsl #?2\]`.
