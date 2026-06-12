# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sbc.c

## Purpose
- AArch64 target-specific test coverage for `sbc.c`. It centers on top-level functions `test_si`, `test_di`, `main`; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `test_si`, `test_di`, `main`
- Referenced external or forward-declared functions: `abort`

## Control Flow
- Function flow is mostly straight-line with 2 conditional branches; test success is determined by compile results or emitted code shape rather than rich runtime state.
- The functions are intentionally independent, so each one isolates a separate pattern, operand shape, or ABI transition for the backend to lower.
- `main` acts as the runtime verdict path when present; nonzero exits or trap calls would indicate semantic failure in a `dg-do run` configuration.

## Dependencies
- Harness-supplied build flags: `{ dg-options "-O2 --save-temps" }`
- Referenced call targets or helper APIs: `abort`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.

## Test/Build Signals
- DejaGnu directives: `{ dg-do run }`; `{ dg-options "-O2 --save-temps" }`; `{ dg-final { scan-assembler "sbc\tw\[0-9\]+, w\[0-9\]+, w\[0-9\]+\n" } }`; `{ dg-final { scan-assembler "sbc\tx\[0-9\]+, x\[0-9\]+, x\[0-9\]+\n" } }`
- Post-build validation relies on: `{ dg-final { scan-assembler "sbc\tw\[0-9\]+, w\[0-9\]+, w\[0-9\]+\n" } }`; `{ dg-final { scan-assembler "sbc\tx\[0-9\]+, x\[0-9\]+, x\[0-9\]+\n" } }`
- The source contains 3 explicit `return` statements, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
