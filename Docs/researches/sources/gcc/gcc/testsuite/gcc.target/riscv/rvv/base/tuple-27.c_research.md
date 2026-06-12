# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/tuple-27.c

## Purpose
Exercises explicit tuple register-to-register moves through fixed RVV register assignments so the backend emits the expected `vmv1r.v` chain when a 3-field tuple is copied between architectural vector registers.

## Important APIs/Data Structures
- Fixed architectural vector register variables: `register vint8mf4x3_t v1 asm("v1"|"v2")` and `v2` to force concrete move sequences.

## Control Flow
Both helpers load a tuple into a fixed vector register variable, emit an inline-asm use to keep the register live, assign it to another fixed register variable, store it, and emit a second inline-asm use. The only “flow” is the forced register copy path.

## Dependencies
- Headers: riscv_vector.h
- DejaGnu mode: compile }
- Primary compile options: -O3 -march=rv32gcv -mabi=ilp32d

## Integration Points
- Touches GCC handling of RVV tuple typedefs, tuple register groups, and tuple memory layout decisions.
- Integrates with the GCC testsuite DejaGnu harness through `check-function-bodies` or `scan-assembler*` directives, so success depends on stable code generation rather than runtime output.

## Risks
- The test is code-shape oriented, so backend pattern renaming, instruction selection drift, or front-end builtin rule changes are the main failure modes.

## Test/Build Signals
Compile mode: compile }. Target/options: -O3 -march=rv32gcv -mabi=ilp32d. Assembler/body signals: scan-assembler-times {vmv1r\.v\tv4,v3; scan-assembler-times {vmv1r\.v\tv3,v2; scan-assembler-times {vmv1r\.v\tv2,v1; scan-assembler-times {vmv1r\.v\tv1,v2; scan-assembler-times {vmv1r\.v\tv2,v3; plus 1 more `dg-final` checks.
