# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/shadow_call_stack_4.c

## Purpose
- shadow call stack instrumentation coverage; the source comment describes it as testing the disable of shadow call stack.. It centers on top-level functions `__attribute__`; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `__attribute__`
- Referenced external or forward-declared functions: `foo`
- Attributes or ABI markers: `no_sanitize("shadow-call-stack"`

## Control Flow
- Function flow is mostly straight-line with 1 inline-assembly site; test success is determined by compile results or emitted code shape rather than rich runtime state.

## Dependencies
- Harness-supplied build flags: `{ dg-options "-O2 -fno-omit-frame-pointer -fsanitize=shadow-call-stack -ffixed-x18 -fno-exceptions" }`
- Referenced call targets or helper APIs: `foo`, `no_sanitize`, `func1`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Also integrates with ABI-specific backend logic via attributes such as `no_sanitize("shadow-call-stack"`.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-options "-O2 -fno-omit-frame-pointer -fsanitize=shadow-call-stack -ffixed-x18 -fno-exceptions" }`; `{ dg-skip-if "conflicts with x18" { aarch64- -vxworks } }`; `{ dg-final { scan-assembler-not {str\tx30, \[x18\], #?8} } }`; `{ dg-final { scan-assembler-not {ldr\tx30, \[x18, #?-8\]!} } }`; `{ dg-final { scan-assembler-times {stp\tx29, x30, \[sp, -[0-9]+\]!} 1 } }`; `{ dg-final { scan-assembler-times {ldp\tx29, x30, \[sp\], [0-9]+} 1 } }`
- Post-build validation relies on: `{ dg-final { scan-assembler-not {str\tx30, \[x18\], #?8} } }`; `{ dg-final { scan-assembler-not {ldr\tx30, \[x18, #?-8\]!} } }`; `{ dg-final { scan-assembler-times {stp\tx29, x30, \[sp, -[0-9]+\]!} 1 } }`; `{ dg-final { scan-assembler-times {ldp\tx29, x30, \[sp\], [0-9]+} 1 } }`
- The source contains 1 explicit `return` statement, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
