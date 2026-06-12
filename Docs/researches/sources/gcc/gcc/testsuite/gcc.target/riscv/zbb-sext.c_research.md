# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zbb-sext.c

## Purpose
Exercises instruction selection for the standard Zbb bit-manip extension. Each file encodes a small arithmetic, rotate, compare, or boolean idiom chosen to collapse into one or a few Zbb mnemonics with stable scan expectations.

## Important APIs/Data Structures
- Test entry points: `foo1, foo2`.
- Included headers or helper sources: `<stdint-gcc.h>`.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-O2 -march=rv64gc_zbb -mabi=lp64`.
- Harness mode and gating: `/* { dg-do compile } */`.
- Header/helper dependencies named in the file: `<stdint-gcc.h>`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. It also relies on textual inclusion of `<stdint-gcc.h>` without needing extra runtime scaffolding. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler "sext.b" } } */, /* { dg-final { scan-assembler "sext.h" } } */`. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-O2 -march=rv64gc_zbb -mabi=lp64" } */`
- `/* { dg-final { scan-assembler "sext.b" } } */`
- `/* { dg-final { scan-assembler "sext.h" } } */`
