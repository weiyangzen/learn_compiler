# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/shadow_call_stack_8.c

## Purpose
- shadow call stack instrumentation coverage; the source comment describes it as verify: -fomit-frame-pointer -fsanitize=shadow-call-stack -fno-exceptions -ffixed-x18. without outgoing. total frame <= 512 but > 256. callee-saved reg: x19, x20, x30. optimized code should use "stp x19, x20, [sp, -x]!" to save x19, x20 in prologue. optimiz.... It centers on top-level functions `func1`; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `func1`

## Control Flow
- Function flow is mostly straight-line with 1 inline-assembly site; test success is determined by compile results or emitted code shape rather than rich runtime state.

## Dependencies
- Harness-supplied build flags: `{ dg-options "-O0 -fomit-frame-pointer -fsanitize=shadow-call-stack -fno-exceptions -ffixed-x18 --save-temps -fno-stack-protector" }`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-options "-O0 -fomit-frame-pointer -fsanitize=shadow-call-stack -fno-exceptions -ffixed-x18 --save-temps -fno-stack-protector" }`; `{ dg-skip-if "conflicts with x18" { aarch64- -vxworks } }`; `{ dg-final { scan-assembler-times {stp\tx19, x20, \[sp, -[0-9]+\]!} 1 } }`; `{ dg-final { scan-assembler-times {str\tx30, \[sp} 1 } }`; `{ dg-final { scan-assembler {ldp\tx19, x20, \[sp\], [0-9]+} } }`; `{ dg-final { scan-assembler-not {ld[r|p]\tx30, \[sp} } }`
- Post-build validation relies on: `{ dg-final { scan-assembler-times {stp\tx19, x20, \[sp, -[0-9]+\]!} 1 } }`; `{ dg-final { scan-assembler-times {str\tx30, \[sp} 1 } }`; `{ dg-final { scan-assembler {ldp\tx19, x20, \[sp\], [0-9]+} } }`; `{ dg-final { scan-assembler-not {ld[r|p]\tx30, \[sp} } }`
- The source contains 1 explicit `return` statement, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
