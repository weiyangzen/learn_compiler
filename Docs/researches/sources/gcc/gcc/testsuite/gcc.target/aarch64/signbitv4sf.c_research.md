# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/signbitv4sf.c

## Purpose
- AArch64 target-specific test coverage for `signbitv4sf.c`. It centers on top-level functions `foo`, `main`; key operations through `__builtin_signbit`; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `foo`, `main`
- Referenced external or forward-declared functions: `abort`
- Compiler builtins or ACLE intrinsics under test: `__builtin_signbit`
- Macro-level contract: `#define N 1024`

## Control Flow
- Function flow is mostly straight-line with 2 conditional branches, 2 explicit loops; test success is determined by compile results or emitted code shape rather than rich runtime state.
- The functions are intentionally independent, so each one isolates a separate pattern, operand shape, or ABI transition for the backend to lower.
- `main` acts as the runtime verdict path when present; nonzero exits or trap calls would indicate semantic failure in a `dg-do run` configuration.

## Dependencies
- Harness-supplied build flags: `{ dg-additional-options "-O3 --save-temps" }`
- Referenced call targets or helper APIs: `abort`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Touches GCC internal builtin expansion through `__builtin_signbit`.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.
- Builtin-focused cases are sensitive to optimization level and middle-end canonicalization, because different but equivalent trees may avoid the expected expansion path.

## Test/Build Signals
- DejaGnu directives: `{ dg-do run }`; `{ dg-additional-options "-O3 --save-temps" }`; `{ dg-final { scan-assembler-not {-2147483648} } }`; `{ dg-final { scan-assembler {\tushr\tv[0-9]+.4s, v[0-9]+.4s, 31} } }`
- Post-build validation relies on: `{ dg-final { scan-assembler-not {-2147483648} } }`; `{ dg-final { scan-assembler {\tushr\tv[0-9]+.4s, v[0-9]+.4s, 31} } }`
- The source contains 1 explicit `return` statement, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
