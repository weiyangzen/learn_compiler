# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/popcount-2.c

## Purpose
- This file checks that GCC recognizes popcount idioms for RVV auto-vectorization and lowers them to `vcpop.v` when the required vector bit-manipulation support is available.

## Important APIs/Data Structures
- The central API under test is `__builtin_popcount`.
- Important data structures are the file-scope arrays used as test fixtures: `x` (int), `y` (int).
- The named loop entry points are intentionally marked `noipa`, keeping them available as concrete vectorization targets in the generated assembly and dumps.

## Control Flow
- There is no executable `main`; the file’s observable behavior is entirely through DejaGnu directives and the macro-expanded function body emitted during compilation.
- Compilation success is not the only signal: `dg-final` directives scan the resulting assembly or vectorizer dumps to confirm the intended lowering decision.

## Dependencies
- Additional run or compile flags are injected through `dg-additional-options`: `-mrvv-vector-bits=scalable -fno-vect-cost-model -fdump-tree-slp-details`.
- It also relies on named DejaGnu option bundles via `dg-add-options`: `riscv_v`.

## Integration Points
- The file integrates with the GCC testsuite through tree-dump or assembler scans rather than a bespoke runtime harness, making it part of the compiler-behavior regression net for RVV popcount vectorization.

## Risks
- These tests are tightly coupled to successful auto-vectorization. Small changes in loop form, target feature gating, or dump wording can break the checks without changing popcount semantics.

## Test/Build Signals
- Additional execution or build flags: `-mrvv-vector-bits=scalable -fno-vect-cost-model -fdump-tree-slp-details`.
- Post-build validation relies on: `scan-tree-dump-times "vectorizing stmts using SLP" 1 "slp2"`; `scan-assembler "vcpop.v" { target { riscv_zvbb } }`.
