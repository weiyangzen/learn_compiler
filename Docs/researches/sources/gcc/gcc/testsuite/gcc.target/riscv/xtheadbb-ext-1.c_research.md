# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/xtheadbb-ext-1.c

## Purpose
Exercises instruction selection or feature-macro exposure for a T-Head RISC-V extension. Most files are compact wrappers chosen to produce one distinctive instruction family so the assembler scans can detect backend drift quickly.

## Important APIs/Data Structures
- Test entry points: `sext64_32, sext64_16, sext64_8, sext32_64, sext32_16, sext32_8, sext16_64, sext16_32, sext16_8, sext8_64, and 2 more`.
- Data shape is intentionally simple so code-generation differences are attributable to target options rather than library behavior.

## Control Flow
The file uses a bank of compact wrappers to isolate many related lowering cases. The visible code contains 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most functions are single-purpose probes with almost no ambient control flow.

## Dependencies
- Compiler options under test: `-march=rv64gc_xtheadbb, -march=rv32gc_xtheadbb`.
- Harness mode and gating: `/* { dg-do compile { target { ! riscv_abi_e } } } */, /* { dg-skip-if "" { *-*-* } { "-O0" "-Os" "-Og" } } */`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler-not {\mslli} } } */, /* { dg-final { scan-assembler-not {\msrli} } } */`. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.

## Test/Build Signals
- `/* { dg-do compile { target { ! riscv_abi_e } } } */`
- `/* { dg-options "-march=rv64gc_xtheadbb" { target { rv64 } } } */`
- `/* { dg-options "-march=rv32gc_xtheadbb" { target { rv32 } } } */`
- `/* { dg-skip-if "" { *-*-* } { "-O0" "-Os" "-Og" } } */`
- `/* { dg-final { scan-assembler-not {\mslli} } } */`
- `/* { dg-final { scan-assembler-not {\msrli} } } */`
