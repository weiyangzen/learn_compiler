# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/preserve_none_1.c

## Purpose
- ABI and calling-convention validation for `[[gnu::preserve_none]]`; the source comment describes it as preserve_none_caller1: ?#APP nop ?#NO_APP ret. It centers on top-level functions `preserve_none_caller1`, `preserve_none_caller2`, `preserve_none_caller3`, `preserve_none_caller4`, and others; key operations through `void`; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `preserve_none_caller1`, `preserve_none_caller2`, `preserve_none_caller3`, `preserve_none_caller4`, `preserve_none_caller5`, `normal_caller1`, `normal_caller2`
- Referenced external or forward-declared functions: `normal_callee`, `preserve_none_callee`, `callee`
- Important data types: `__SVBool_t`
- Compiler builtins or ACLE intrinsics under test: `void`
- Attributes or ABI markers: `gnu::preserve_none`

## Control Flow
- Function flow is mostly straight-line with 1 inline-assembly site; test success is determined by compile results or emitted code shape rather than rich runtime state.
- The functions are intentionally independent, so each one isolates a separate pattern, operand shape, or ABI transition for the backend to lower.

## Dependencies
- Compiler target controls: `#pragma GCC target "+sve"`
- Harness-supplied build flags: `{ dg-options "-O2 -fno-schedule-insns2" }`
- Referenced call targets or helper APIs: `normal_callee`, `preserve_none_callee`, `void`, `callee`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Also integrates with ABI-specific backend logic via attributes such as `gnu::preserve_none`.
- Uses `#pragma GCC target` state to switch architectural features inside a single translation unit, which couples it to option parsing and feature macro propagation.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.
- Compile-time feature-macro expectations depend on exact target-option parsing; backend or preprocessor changes can break the test even when generated machine code remains correct.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-options "-O2 -fno-schedule-insns2" }`; `{ dg-final { check-function-bodies " " "" "" } }`; `{ dg-skip-if "" { - -mingw } }`
- Post-build validation relies on: `{ dg-final { check-function-bodies " " "" "" } }`
- The source contains 2 explicit `return` statements, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
