# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/sibcall_9.c

## Purpose
tail-call eligibility test under streaming and ZA-state contracts.

## Important APIs/Data Structures
- Key intrinsics/builtins: `void`, `__arm_preserves`, `__arm_out`, `__arm_inout`, `__arm_in`.
- Attribute surface: `__arm_preserves("za")`, `__arm_out("zt0")`, `__arm_inout("za")`, `__arm_inout`, `__arm_in("zt0")`, `__arm_preserves("zt0")`.

## Control Flow
- The file is organized as a sequence of independent micro-tests such as `caller_inout`, `caller_in`, `caller_out`, `caller_preserves`.
- The expected path is largely linear, with DejaGNU comments asserting that lowering introduces instructions such as `str`, `bl`, `ldr`, `ret`.

## Dependencies
- Target toggles: `#pragma GCC target "+sme2"`.
- The test depends on the AArch64 backend honoring per-function or per-file target-feature changes, which is central to the scenario being checked.

## Integration Points
- DejaGNU integration: `// { dg-final { check-function-bodies "**" "" } }`.
- External call surface: `gen_zt0`, `callee`, `caller_inout`, `caller_in`, `caller_out`, `caller_preserves`.
- Backend/runtime hooks under test: `callee`.

## Risks
- Assembler regexes are brittle by design: instruction selection, prologue shape, or register allocation changes can require testcase updates.
- ZA-sharing annotations are easy to miscompile because correctness depends on invisible architectural state in addition to ordinary registers.

## Test/Build Signals
- Compiler options: `// { dg-options "-O2 -fno-schedule-insns -fno-schedule-insns2" }`.
- Assembly checks: 1 DejaGNU scan or body-check directive(s) validate the generated output.
