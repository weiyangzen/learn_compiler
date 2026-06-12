# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/vf_avl-1.c

## Purpose
Checks that a 2-byte GNU vector type maps to a fixed AVL of 2 and uses `vsetivli` with the expected `e8,mf8` policy when RVV vector bits are fixed by `-mrvv-vector-bits=zvl`.

## Important APIs/Data Structures
- Custom GNU vector type: `typedef int8_t vnx2qi __attribute__((vector_size(2)))`

## Control Flow
A single noinline helper builds a 2-byte GNU vector from two scalar bytes and stores it. There is no branching; the test is about the fixed-length vector type translating into the right AVL and policy bits.

## Dependencies
- Headers: stdint-gcc.h
- DejaGnu mode: compile }
- Primary compile options: -O3 -march=rv32gcv -mabi=ilp32d -mrvv-vector-bits=zvl

## Integration Points
- Integrates with the GCC testsuite DejaGnu harness through `check-function-bodies` or `scan-assembler*` directives, so success depends on stable code generation rather than runtime output.
- Observes the RVV configuration path (`vsetvli`/`vsetivli` or `vsetvl` builtins), which is where extension restrictions and AVL choices surface.

## Risks
- The test is code-shape oriented, so backend pattern renaming, instruction selection drift, or front-end builtin rule changes are the main failure modes.

## Test/Build Signals
Compile mode: compile }. Target/options: -O3 -march=rv32gcv -mabi=ilp32d -mrvv-vector-bits=zvl. Assembler/body signals: scan-assembler {vsetivli\s+zero,\s*2,\s*e8,\s*mf8,\s*t[au],\s*m[au].
