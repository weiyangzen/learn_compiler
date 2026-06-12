# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/zvfhmin-1.c
## Purpose
This compile-only file checks that GCC does not emit half-precision RVV arithmetic when targeting `zvfhmin`, which only guarantees loads, stores, and conversions for `_Float16`. It uses a small set of scalar loops over `_Float16` arithmetic and integer-conversion patterns as probes for illegal HFmode vector operations.

## Important APIs/Data Structures
The file defines probe functions `f0`, `f1`, `f2`, `f3`, `f4`, `f6`, `f7`, `f8`, `f9`, `f10`, `f11` that cover negation, addition, subtraction, multiplication, division, absolute value, square root, and integer/half conversions. Each function is a simple pointer-and-length loop over scalar arrays; there are no helper headers beyond `<stdint-gcc.h>`. The decisive test API is the final RTL dump scan set, which forbids patterns such as `plus:VNx\[0-9\]+HF`, `minus:VNx\[0-9\]+HF`, `mult:VNx\[0-9\]+HF`, `div:VNx\[0-9\]+HF` and related HFmode operations.

## Control Flow
Compilation lowers each probe loop under `-fdump-rtl-final` while the target is constrained to `rv32gcv_zvfhmin`. After final RTL is produced, DejaGNU asserts that no vector RTL for `_Float16` arithmetic, sqrt, or conversion remains in the dump. The test intentionally allows GCC to vectorize after promotion to wider float types; the failure condition is specifically the appearance of illegal HFmode vector operations, not vectorization in general.

## Dependencies
The DejaGNU driver line is `/* { dg-do compile } */`. Key test options or gating are carried by `/* { dg-options "-march=rv32gcv_zvfhmin -mabi=ilp32d -mrvv-vector-bits=scalable -ffast-math -fdump-rtl-final" } */`. Source-level dependencies are the included headers `<stdint-gcc.h>`. The file is self-contained apart from `<stdint-gcc.h>` and GCC's RTL dump machinery, which makes it one of the few tests in this work item that does not rely on a shared local harness.

## Integration Points
This file sits at the boundary between RVV autovectorization and ISA feature legality, complementing the positive `zve*` vectorization-gate tests elsewhere in the same subset. Its loops are intentionally straightforward so that any forbidden HFmode vector op in the dump is attributable to ISA misuse rather than to source complexity.

## Risks
RTL-pattern negative tests are vulnerable to internal naming changes in GCC even if the backend still honors the same ISA restriction. Because the file allows promotion-based vectorization, diagnosing a failure requires checking whether GCC emitted an actually illegal HFmode vector op or merely changed its internal RTL spelling. The test focuses on operation classes listed in the comment, so new illegal optimization paths outside that list would need additional probe functions or scan patterns.

## Test/Build Signals
`/* { dg-do compile } */` makes this compile-only. `/* { dg-options "-march=rv32gcv_zvfhmin -mabi=ilp32d -mrvv-vector-bits=scalable -ffast-math -fdump-rtl-final" } */` enables the final RTL dump that the negative scans consume. Passing requires every `scan-rtl-dump-not` directive to succeed, meaning no forbidden HFmode vector RTL survived final lowering.
