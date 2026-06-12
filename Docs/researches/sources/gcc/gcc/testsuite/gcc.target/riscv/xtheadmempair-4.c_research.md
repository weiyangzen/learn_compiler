# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/xtheadmempair-4.c

## Purpose
Exercises paired load/store formation for the `xtheadmempair` extension. The tests look for profitable pairing in ordinary code and in more delicate contexts such as interrupt handlers or floating-point CSR save/restore sequences.

## Important APIs/Data Structures
- Test entry points: `foo`.
- External integration points referenced directly: `bar`.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-march=rv64gc_xtheadmempair -mtune=thead-c906 -funwind-tables, -march=rv32gc_xtheadmempair -mtune=thead-c906 -funwind-tables`.
- Harness mode and gating: `/* { dg-do compile { target { ! riscv_abi_e } } } */, /* { dg-skip-if "" { *-*-* } { "-O0" "-O1" "-g" "-Oz" "-Os" "-flto" } } */`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler-times "th.sdd\t" 1 { target { rv64 } } } } */, /* { dg-final { scan-assembler ".cfi_offset 8, -16" { target { rv64 } } } } */, /* { dg-final { scan-assembler ".cfi_offset 1, -8" { target { rv64 } } } } */, /* { dg-final { scan-assembler-times "th.swd\t" 1 { target { rv32 } } } } */, and 6 more`. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.
- Prologue/epilogue and CFI scans are brittle because unrelated frame-layout changes can perturb offsets without changing functional correctness.

## Test/Build Signals
- `/* { dg-do compile { target { ! riscv_abi_e } } } */`
- `/* { dg-skip-if "" { *-*-* } { "-O0" "-O1" "-g" "-Oz" "-Os" "-flto" } } */`
- `/* { dg-options "-march=rv64gc_xtheadmempair -mtune=thead-c906 -funwind-tables" { target { rv64 } } } */`
- `/* { dg-options "-march=rv32gc_xtheadmempair -mtune=thead-c906 -funwind-tables" { target { rv32 } } } */`
- `/* { dg-final { scan-assembler-times "th.sdd\t" 1 { target { rv64 } } } } */`
- `/* { dg-final { scan-assembler ".cfi_offset 8, -16" { target { rv64 } } } } */`
- `/* { dg-final { scan-assembler ".cfi_offset 1, -8" { target { rv64 } } } } */`
- `/* { dg-final { scan-assembler-times "th.swd\t" 1 { target { rv32 } } } } */`
- `/* { dg-final { scan-assembler ".cfi_offset 8, -8" { target { rv32 } } } } */`
- `/* { dg-final { scan-assembler ".cfi_offset 1, -4" { target { rv32 } } } } */`
- `/* { dg-final { scan-assembler ".cfi_restore 1" } } */`
- `/* { dg-final { scan-assembler ".cfi_restore 8" } } */`
