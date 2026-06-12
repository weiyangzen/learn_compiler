# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/reg-alloc-3.c

## Purpose
- AArch64 target-specific test coverage for `reg-alloc-3.c`; the source comment describes it as the thing we're testing here is that the !head->inner path of the outer loop body has no stack accesses. It's possible that we'll need to update this pattern for unrelated code changes. but the test should be XFAILed rather than changed if any new stack acc.... It centers on top-level functions `foo`; key operations through `__builtin_expect_with_probability`; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `foo`
- Referenced external or forward-declared functions: `ext`
- Important data types: `L`
- Compiler builtins or ACLE intrinsics under test: `__builtin_expect_with_probability`
- Macro-level contract: `#define PROB 0.1`

## Control Flow
- Function flow is mostly straight-line with 1 conditional branch, 2 explicit loops, 2 inline-assembly sites; test success is determined by compile results or emitted code shape rather than rich runtime state.

## Dependencies
- Harness-supplied build flags: `{ dg-options "-O2 -fno-schedule-insns -fno-schedule-insns2" }`
- Referenced call targets or helper APIs: `ext`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Touches GCC internal builtin expansion through `__builtin_expect_with_probability`.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.
- Builtin-focused cases are sensitive to optimization level and middle-end canonicalization, because different but equivalent trees may avoid the expected expansion path.

## Test/Build Signals
- DejaGnu directives: `{ dg-options "-O2 -fno-schedule-insns -fno-schedule-insns2" }`; `{ dg-final { check-function-bodies " " "" "" { target lp64 } } }`
- Post-build validation relies on: `{ dg-final { check-function-bodies " " "" "" { target lp64 } } }`
