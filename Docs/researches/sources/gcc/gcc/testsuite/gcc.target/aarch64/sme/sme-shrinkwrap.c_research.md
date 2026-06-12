# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/sme-shrinkwrap.c

## Purpose
shrink-wrap and runtime correctness test for streaming functions.

## Important APIs/Data Structures
- Key intrinsics/builtins: `sve`, `__arm_streaming`, `svcntd`, `__arm_locally_streaming`, `svcntsd`, `__builtin_abort`.
- Attribute surface: `__arm_streaming`, `__arm_locally_streaming`.

## Control Flow
- The file is organized as a sequence of independent micro-tests such as `foo`, `bar`, `baz`.
- The expected path is largely linear, with DejaGNU comments asserting that lowering introduces instructions such as `cbnz`, `cntd`, `ret`, `smstart`.
- This file also has a runtime verdict path, so the generated code must be both structurally correct and executable on SME-capable hardware when the test harness runs it.

## Dependencies
- Includes: `arm_sme.h`.
- Target toggles: `#pragma GCC target "+sve"`.
- The test depends on the AArch64 backend honoring per-function or per-file target-feature changes, which is central to the scenario being checked.
- SME ACLE headers and builtin definitions are required for parsing the vector, ZA, and streaming-mode operations used in the testcase.

## Integration Points
- DejaGNU integration: `/* { dg-final { check-function-bodies "**" "" } } */`.
- External call surface: `callee`, `baz`.
- Backend/runtime hooks under test: `run`, `callee`.

## Risks
- Assembler regexes are brittle by design: instruction selection, prologue shape, or register allocation changes can require testcase updates.
- The test guards ABI transitions around streaming mode and ZA state, so regressions here can signal call-clobber, unwind, or state-restoration bugs.

## Test/Build Signals
- Execution mode directives: `/* { dg-do run { target { aarch64_sme_hw && aarch64_sve_hw } } } */`, `/* { dg-do compile { target { ! { aarch64_sme_hw && aarch64_sve_hw } } } } */`.
- Compiler options: `/* { dg-options "-O3 -fshrink-wrap -save-temps" } */`.
- Assembly checks: 1 DejaGNU scan or body-check directive(s) validate the generated output.
- Runtime signal: `main` calls `__builtin_abort` on mismatch, so hardware-enabled runs provide an execution-level check in addition to assembly inspection.
