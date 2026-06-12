# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zba-shNadd-03.c

## Purpose
Exercises code-generation patterns for the standard Zba address-generation extension. The wrappers use simple arithmetic identities such as shifted adds, zero-extension, or word-add forms so the backend can fold them into dedicated `sh*add`, `adduw`, or related instructions.

## Important APIs/Data Structures
- Test entry points: `foos, fooi, fooll, ufoos, ufooi, ufooll`.
- Data shape is intentionally simple so code-generation differences are attributable to target options rather than library behavior.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-march=rv64gc_zba -mabi=lp64`.
- Harness mode and gating: `/* { dg-do compile } */, /* { dg-skip-if "" { *-*-* } { "-O0" } } */`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler-times "sh1add\t" 1 } } */, /* { dg-final { scan-assembler-times "sh2add\t" 1 } } */, /* { dg-final { scan-assembler-times "sh3add\t" 1 } } */, /* { dg-final { scan-assembler-times "sh3add.uw" 1 } } */, and 2 more`. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-march=rv64gc_zba -mabi=lp64" } */`
- `/* { dg-skip-if "" { *-*-* } { "-O0" } } */`
- `/* { dg-final { scan-assembler-times "sh1add\t" 1 } } */`
- `/* { dg-final { scan-assembler-times "sh2add\t" 1 } } */`
- `/* { dg-final { scan-assembler-times "sh3add\t" 1 } } */`
- `/* { dg-final { scan-assembler-times "sh3add.uw" 1 } } */`
- `/* { dg-final { scan-assembler-times "sh3add.uw" 1 } } */`
- `/* { dg-final { scan-assembler-times "sh3add.uw" 1 } } */`
