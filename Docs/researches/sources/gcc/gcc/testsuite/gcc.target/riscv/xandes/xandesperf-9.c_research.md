# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/xandes/xandesperf-9.c

## Purpose
Exercises Andes custom performance-extension builtins and their instruction mappings. The file keeps the wrappers minimal so the final assembler scans can attribute each observed `nds.*` mnemonic directly to the builtin under test.

## Important APIs/Data Structures
- Test entry points: `foo_ub, foo_uh, foo_ui, foo_ud`.
- Data shape is intentionally simple so code-generation differences are attributable to target options rather than library behavior.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-march=rv64gc_xandesperf -mabi=lp64`.
- Harness mode and gating: `/* { dg-do compile { target { rv64 } } } */, /* { dg-skip-if "" { *-*-* } { "-O0" "-Og" } } */`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler-times {\mnds.lea.b.ze} 1 } } */, /* { dg-final { scan-assembler-times {\mnds.lea.h.ze} 1 } } */, /* { dg-final { scan-assembler-times {\mnds.lea.w.ze} 1 } } */, /* { dg-final { scan-assembler-times {\mnds.lea.d.ze} 1 } } */`. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.

## Test/Build Signals
- `/* { dg-do compile { target { rv64 } } } */`
- `/* { dg-options "-march=rv64gc_xandesperf -mabi=lp64" } */`
- `/* { dg-skip-if "" { *-*-* } { "-O0" "-Og" } } */`
- `/* { dg-final { scan-assembler-times {\mnds.lea.b.ze} 1 } } */`
- `/* { dg-final { scan-assembler-times {\mnds.lea.h.ze} 1 } } */`
- `/* { dg-final { scan-assembler-times {\mnds.lea.w.ze} 1 } } */`
- `/* { dg-final { scan-assembler-times {\mnds.lea.d.ze} 1 } } */`
