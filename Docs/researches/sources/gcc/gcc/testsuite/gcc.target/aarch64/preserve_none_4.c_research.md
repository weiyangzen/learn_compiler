# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/preserve_none_4.c

## Purpose
- ABI and calling-convention validation for `[[gnu::preserve_none]]`; the source comment describes it as check the pcs argument order is correct. Should be x20-28, x0-7, x10-14, x9, x15 and that the return arg is x0. It centers on backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Attributes or ABI markers: `gnu::preserve_none, gnu::noinline,
    gnu::noipa`, `gnu::preserve_none`

## Control Flow
- The visible source file contains almost no executable logic of its own; operational flow is delegated to included helper fragments or the test harness.

## Dependencies
- Harness-supplied build flags: `{ dg-options "-O2 -fno-schedule-insns2" }`
- Referenced call targets or helper APIs: `no_arg_stack_use_callee`, `arg_stack_use_callee`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Also integrates with ABI-specific backend logic via attributes such as `gnu::preserve_none, gnu::noinline,
    gnu::noipa`, `gnu::preserve_none`.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-options "-O2 -fno-schedule-insns2" }`; `{ dg-final { check-function-bodies " " "" "" } }`; `{ dg-skip-if "" { - -mingw } }`
- Post-build validation relies on: `{ dg-final { check-function-bodies " " "" "" } }`
- The source contains 2 explicit `return` statements, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
