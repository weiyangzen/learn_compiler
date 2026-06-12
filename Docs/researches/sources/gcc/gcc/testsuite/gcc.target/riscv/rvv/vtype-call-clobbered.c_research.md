# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vtype-call-clobbered.c

## Purpose
Checks that GCC treats `vtype` as clobbered across ordinary calls and inline asm that names `vtype`, while still reusing setup across adjacent loops that stay within one uninterrupted vector region.

## Important APIs/data structures
- Functions/wrappers: v_loop, vec1, vec2, vec3.
- Vector and mask types: vuint8mf8_t.

## Control flow
Top-level entry points are v_loop, vec1, vec2, vec3. The file contains 1 loop construct(s), which is the main place where vector configuration reuse or reinsertion is exercised.

## Dependencies
Direct includes: "riscv_vector.h". Build options require RISC-V targets/features such as rv64gcv, lp64d. The RVV tests depend on `riscv_vector.h`, the DejaGnu `dg-*` harness, and a GCC configuration that recognizes the requested `-march`, `-mabi`, and vector-bit settings.

## Integration points
The testcase connects C intrinsic usage to GCC's RVV `insert-vsetvl` and instruction selection passes; success is measured by final assembly or RTL-dump shape rather than by execution. Integration with the testsuite harness is encoded through 1 scan directive(s) that match assembler text or pass dumps.

## Risks
The assertions are text-pattern based, so benign backend changes in register allocation, scheduling, or mnemonic formatting can break the test without changing semantics.

## Test/build signals
DejaGnu directives present: /* { dg-do compile } */, /* { dg-options "-march=rv64gcv -mabi=lp64d -O2" } */, /* { dg-skip-if "" { *-*-* } { "-O0" "-Og" "-Os" "-Oz" } } */, /* { dg-final { scan-assembler-times {vsetvli} 5 } } */. Compilation is driven by options such as -march=rv64gcv -mabi=lp64d -O2. Post-build validation uses 1 scan directive(s) to match assembler or RTL dump output.
