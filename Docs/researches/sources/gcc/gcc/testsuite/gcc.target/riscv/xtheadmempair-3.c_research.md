# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/xtheadmempair-3.c

## Purpose
Exercises paired load/store formation for the `xtheadmempair` extension. The tests look for profitable pairing in ordinary code and in more delicate contexts such as interrupt handlers or floating-point CSR save/restore sequences.

## Important APIs/Data Structures
- Test entry points: `baz`.
- Feature-macro contract: `__riscv_xlen` must be defined as expected.
- Notable types/data structures: `uint32_t, uint64_t`.
- Included headers or helper sources: `<inttypes.h>`.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 1 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-march=rv64gc_xtheadmempair -mtune=thead-c906, -march=rv32gc_xtheadmempair -mtune=thead-c906`.
- Harness mode and gating: `/* { dg-do compile { target { ! riscv_abi_e } } } */, /* { dg-skip-if "" { *-*-* } { "-O0" "-O1" "-g" "-Oz" "-Os" "-flto" } } */`.
- Header/helper dependencies named in the file: `<inttypes.h>`.
- Preprocessor dependency on feature macros: `__riscv_xlen`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. It also relies on textual inclusion of `<inttypes.h>` without needing extra runtime scaffolding. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler-times "th.ldd\t" 4 { target { rv64 } } } } */, /* { dg-final { scan-assembler-times "th.sdd\t" 4 { target { rv64 } } } } */, /* { dg-final { scan-assembler-times "th.lwd\t" 4 { target { rv32 } } } } */, /* { dg-final { scan-assembler-times "th.swd\t" 4 { target { rv32 } } } } */`. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.
- Feature-macro tests can fail due to naming-policy or `-march` canonicalization changes even when the underlying extension still works.

## Test/Build Signals
- `/* { dg-do compile { target { ! riscv_abi_e } } } */`
- `/* { dg-skip-if "" { *-*-* } { "-O0" "-O1" "-g" "-Oz" "-Os" "-flto" } } */`
- `/* { dg-options "-march=rv64gc_xtheadmempair -mtune=thead-c906" { target { rv64 } } } */`
- `/* { dg-options "-march=rv32gc_xtheadmempair -mtune=thead-c906" { target { rv32 } } } */`
- `/* { dg-final { scan-assembler-times "th.ldd\t" 4 { target { rv64 } } } } */`
- `/* { dg-final { scan-assembler-times "th.sdd\t" 4 { target { rv64 } } } } */`
- `/* { dg-final { scan-assembler-times "th.lwd\t" 4 { target { rv32 } } } } */`
- `/* { dg-final { scan-assembler-times "th.swd\t" 4 { target { rv32 } } } } */`
