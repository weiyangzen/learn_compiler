# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zbkb64.c

## Purpose
Checks backend exposure of Zbkb crypto-oriented bit-manip instructions on RV32 or RV64. The wrappers are narrow enough that emitted mnemonics can be tied directly to the builtins or idioms under test.

## Important APIs/Data Structures
- Test entry points: `foo1, foo2, foo3`.
- Backend-facing builtins/intrinsics: `__builtin_riscv_pack, __builtin_riscv_packh, __builtin_riscv_packw`.
- Included headers or helper sources: `<stdint-gcc.h>`.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-O2 -march=rv64gc_zbkb -mabi=lp64`.
- Harness mode and gating: `/* { dg-do compile } */, /* { dg-skip-if "" { *-*-* } { "-g" "-flto"} } */`.
- Header/helper dependencies named in the file: `<stdint-gcc.h>`.
- Backend entry points exercised directly: `__builtin_riscv_pack, __builtin_riscv_packh, __builtin_riscv_packw`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. At the compiler boundary it drives target hooks through `__builtin_riscv_pack, __builtin_riscv_packh, __builtin_riscv_packw`. It also relies on textual inclusion of `<stdint-gcc.h>` without needing extra runtime scaffolding. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler-times "pack\t" 1 } } */, /* { dg-final { scan-assembler-times {\mpackh} 1 } } */, /* { dg-final { scan-assembler-times {\mpackw} 1 } } */`. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.
- Builtin spelling, availability rules, or header prototypes are coupled to these checks; front-end and backend regressions can look similar.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-O2 -march=rv64gc_zbkb -mabi=lp64" } */`
- `/* { dg-skip-if "" { *-*-* } { "-g" "-flto"} } */`
- `/* { dg-final { scan-assembler-times "pack\t" 1 } } */`
- `/* { dg-final { scan-assembler-times {\mpackh} 1 } } */`
- `/* { dg-final { scan-assembler-times {\mpackw} 1 } } */`
