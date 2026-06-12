# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/shadow_call_stack_6.c

## Purpose
- shadow call stack instrumentation coverage; the source comment describes it as verify: -fomit-frame-pointer -fsanitize=shadow-call-stack -fno-exceptions -ffixed-x18. without outgoing. total frame size <= 256. callee-saved reg: x30 only. optimized code should use "str x30, [sp]" to save x30 in prologue. optimized code should not restor.... It centers on backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- The source acts mainly as a harness shell around included helpers: `test_frame_common.h`

## Control Flow
- The visible source file contains almost no executable logic of its own; operational flow is delegated to included helper fragments or the test harness.

## Dependencies
- Direct includes: `test_frame_common.h`
- Harness-supplied build flags: `{ dg-options "-O2 -fomit-frame-pointer -fsanitize=shadow-call-stack -fno-exceptions -ffixed-x18 --save-temps -fno-stack-protector" }`
- Referenced call targets or helper APIs: `t_frame_pattern`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-options "-O2 -fomit-frame-pointer -fsanitize=shadow-call-stack -fno-exceptions -ffixed-x18 --save-temps -fno-stack-protector" }`; `{ dg-skip-if "conflicts with x18" { aarch64- -vxworks } }`; `{ dg-final { scan-assembler-times {str\tx30, \[sp\]} 1 } }`; `{ dg-final { scan-assembler-not {ld[r|p]\tx30, \[sp} } }`
- Post-build validation relies on: `{ dg-final { scan-assembler-times {str\tx30, \[sp\]} 1 } }`; `{ dg-final { scan-assembler-not {ld[r|p]\tx30, \[sp} } }`
