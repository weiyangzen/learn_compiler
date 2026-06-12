# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vsetvl/vlmax_single_vtype-3.c

## Purpose
Validates reuse of a single RVV vtype across one function or loop nest. The source keeps all vector accesses on one type family so the backend can collapse setup to the minimum number of `vsetvli` instructions.

## Important APIs/data structures
- Functions/wrappers: foo1, foo2, foo3.
- Vector and mask types: vuint8mf8_t, vuint8mf4_t, vuint8mf2_t.

## Control flow
Top-level entry points are foo1, foo2, foo3. The file contains 3 loop construct(s), which is the main place where vector configuration reuse or reinsertion is exercised.

## Dependencies
Direct includes: "riscv_vector.h". Build options require RISC-V targets/features such as scalable, rv32gcv, ilp32. The RVV tests depend on `riscv_vector.h`, the DejaGnu `dg-*` harness, and a GCC configuration that recognizes the requested `-march`, `-mabi`, and vector-bit settings.

## Integration points
The testcase connects C intrinsic usage to GCC's RVV `insert-vsetvl` and instruction selection passes; success is measured by final assembly or RTL-dump shape rather than by execution. Integration with the testsuite harness is encoded through 3 scan directive(s) that match assembler text or pass dumps.

## Risks
The assertions are text-pattern based, so benign backend changes in register allocation, scheduling, or mnemonic formatting can break the test without changing semantics. These files are tightly coupled to current `insert-vsetvl` heuristics; changes to CFG cleanup, loop unrolling, or tail-policy defaults can shift the expected `vsetvli` count.

## Test/build signals
DejaGnu directives present: /* { dg-do compile } */, /* { dg-options "-mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32" } */, /* { dg-final { scan-assembler-times {vsetvli\s+[a-x0-9]+,\s*zero,\s*e8,\s*mf8,\s*t[au],\s*m[au]\s+\.L[0-9]+\:\s+vle8\.v\s+v[0-9]+,0\s*\([a-x0-9]+\)} 1 { target { no-opts "-O0" no-opts "-Os" no-opts "-Oz" no-opts "-funroll-loops" no-opts "-g" } } } } */, /* { dg-final { scan-assembler-times {vsetvli\s+[a-x0-9]+,\s*zero,\s*e8,\s*mf4,\s*t[au],\s*m[au]\s+\.L[0-9]+\:\s+vle8\.v\s+v[0-9]+,0\s*\([a-x0-9]+\)} 1 { target { no-opts "-O0" no-opts "-Os" no-opts "-Oz" no-opts "-funroll-loops" no-opts "-g" } } } } */, and 1 more. Compilation is driven by options such as -mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32. Post-build validation uses 3 scan directive(s) to match assembler or RTL dump output.
