# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/tlsdesc.c

## Purpose
Verifies the TLS descriptor code sequence selected by `-mtls-dialect=desc` under PIC. The test is focused on relocation spelling and call-sequence shape rather than on C logic, so it includes a helper source and scans the saved assembly for the expected TLSDESC relocations.

## Important APIs/Data Structures
- Test entry points: none; the file is directive- or macro-driven.
- Included headers or helper sources: `"tls_1.x"`.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-O2 -fpic -mtls-dialect=desc --save-temps`.
- Harness mode and gating: `/* { dg-require-effective-target tls_native } */, /* { dg-require-effective-target fpic } */`.
- Header/helper dependencies named in the file: `"tls_1.x"`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. It also relies on textual inclusion of `"tls_1.x"` without needing extra runtime scaffolding. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler-times "auipc\t\[a-x0-9\]+,%tlsdesc_hi" 1 } } */, /* { dg-final { scan-assembler-times "lw\t\[a-x0-9\]+,%tlsdesc_load_lo" 1 { target { rv32 } } } } */, /* { dg-final { scan-assembler-times "ld\t\[a-x0-9\]+,%tlsdesc_load_lo" 1 { target { rv64 } } } }*/, /* { dg-final { scan-assembler-times "addi\ta0,\[a-x0-9\]+,%tlsdesc_add_lo" 1 } } */, and 1 more`.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.

## Test/Build Signals
- `/* { dg-require-effective-target tls_native } */`
- `/* { dg-options "-O2 -fpic -mtls-dialect=desc --save-temps" } */`
- `/* { dg-require-effective-target fpic } */`
- `/* { dg-final { scan-assembler-times "auipc\t\[a-x0-9\]+,%tlsdesc_hi" 1 } } */`
- `/* { dg-final { scan-assembler-times "lw\t\[a-x0-9\]+,%tlsdesc_load_lo" 1 { target { rv32 } } } } */`
- `/* { dg-final { scan-assembler-times "ld\t\[a-x0-9\]+,%tlsdesc_load_lo" 1 { target { rv64 } } } }*/`
- `/* { dg-final { scan-assembler-times "addi\ta0,\[a-x0-9\]+,%tlsdesc_add_lo" 1 } } */`
- `/* { dg-final { scan-assembler-times "jalr\tt0,\[a-x0-9\]+,%tlsdesc_call" 1 } } */`
- `/* { dg-final { cleanup-saved-temps } } */`
