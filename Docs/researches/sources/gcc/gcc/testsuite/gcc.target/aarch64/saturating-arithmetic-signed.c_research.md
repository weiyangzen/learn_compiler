# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/saturating-arithmetic-signed.c

## Purpose
- saturating arithmetic lowering coverage for AArch64; the source comment describes it as sadd32: asr w([0-9]+), w1, 31 eor w\1, w\1, -2147483648 adds w([0-9]+), (?:w0, w1|w1, w0) csinv w0, w\2, w\1, vc ret. It centers on top-level functions `__attribute__`, `main`; key operations through `__builtin_add_overflow`, `__builtin_sub_overflow`, `__builtin_abort`; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `__attribute__`, `main`
- Compiler builtins or ACLE intrinsics under test: `__builtin_add_overflow`, `__builtin_sub_overflow`, `__builtin_abort`
- Attributes or ABI markers: `noipa`

## Control Flow
- Function flow is mostly straight-line with 22 conditional branches; test success is determined by compile results or emitted code shape rather than rich runtime state.
- The functions are intentionally independent, so each one isolates a separate pattern, operand shape, or ABI transition for the backend to lower.
- `main` acts as the runtime verdict path when present; nonzero exits or trap calls would indicate semantic failure in a `dg-do run` configuration.

## Dependencies
- Direct includes: `limits.h`, `stdbool.h`, `stdint.h`
- Harness-supplied build flags: `{ dg-options "-O2 --save-temps -mearly-ra=none -fno-schedule-insns2" }`
- Referenced call targets or helper APIs: `sadd32`, `sadd32_imm`, `sadd32_imm2`, `ssub32`, `ssub32_imm`, `ssub32_imm2`, `sadd64`, `sadd64_imm`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Touches GCC internal builtin expansion through `__builtin_add_overflow`, `__builtin_sub_overflow`, `__builtin_abort`.
- Also integrates with ABI-specific backend logic via attributes such as `noipa`.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.
- Builtin-focused cases are sensitive to optimization level and middle-end canonicalization, because different but equivalent trees may avoid the expected expansion path.

## Test/Build Signals
- DejaGnu directives: `{ dg-do run }`; `{ dg-options "-O2 --save-temps -mearly-ra=none -fno-schedule-insns2" }`; `{ dg-final { check-function-bodies " " "" "" } }`
- Post-build validation relies on: `{ dg-final { check-function-bodies " " "" "" } }`
- The source contains 13 explicit `return` statements, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
