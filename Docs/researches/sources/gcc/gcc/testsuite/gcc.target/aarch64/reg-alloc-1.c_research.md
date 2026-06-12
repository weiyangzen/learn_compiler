# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/reg-alloc-1.c

## Purpose
- AArch64 target-specific test coverage for `reg-alloc-1.c`. It centers on top-level functions `foo`; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `foo`
- Referenced external or forward-declared functions: `X`, `R2`
- Macro-level contract: `#define R1(X, Y) X (Y##0) X (Y##1) X (Y##2) X (Y##3) \`; `#define R2(X) R1 (X, 0) R1 (X, 1) R1 (X, 2) R1 (X, 3)`; `#define DEFINE(N) extern int x##N;`; `#define CALL(N) b1 (&x##N);`; `#define INC(N) x##N += 1;`

## Control Flow
- Function flow is mostly straight-line with 1 explicit loop; test success is determined by compile results or emitted code shape rather than rich runtime state.

## Dependencies
- Harness-supplied build flags: `{ dg-options "-O2 -fdump-rtl-reload-details" }`
- Referenced call targets or helper APIs: `X`, `R2`, `b1`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-options "-O2 -fdump-rtl-reload-details" }`; `{ dg-final { scan-rtl-dump-not "DI 32 v0" "reload" } }`
- Post-build validation relies on: `{ dg-final { scan-rtl-dump-not "DI 32 v0" "reload" } }`
