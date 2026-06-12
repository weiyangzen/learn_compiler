# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/shadow_call_stack_3.c

## Purpose
- shadow call stack instrumentation coverage; the source comment describes it as testing shadow call stack.. It centers on top-level functions `func1`, `func2`, `func3`, `func4`; key operations through `__builtin_eh_return`; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `func1`, `func2`, `func3`, `func4`
- Referenced external or forward-declared functions: `foo`, `__builtin_eh_return`
- Compiler builtins or ACLE intrinsics under test: `__builtin_eh_return`

## Control Flow
- Function flow is mostly straight-line with 3 inline-assembly sites; test success is determined by compile results or emitted code shape rather than rich runtime state.
- The functions are intentionally independent, so each one isolates a separate pattern, operand shape, or ABI transition for the backend to lower.

## Dependencies
- Harness-supplied build flags: `{ dg-options "-O2 -fsanitize=shadow-call-stack -ffixed-x18 -fno-exceptions" }`
- Referenced call targets or helper APIs: `foo`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Touches GCC internal builtin expansion through `__builtin_eh_return`.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.
- Builtin-focused cases are sensitive to optimization level and middle-end canonicalization, because different but equivalent trees may avoid the expected expansion path.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-options "-O2 -fsanitize=shadow-call-stack -ffixed-x18 -fno-exceptions" }`; `{ dg-skip-if "conflicts with x18" { aarch64- -vxworks } }`; `{ dg-final { scan-assembler-times {str\tx30, \[x18\], #?8} 2 } }`; `{ dg-final { scan-assembler-times {ldr\tx30, \[x18, #?-8\]!} 2 } }`
- Post-build validation relies on: `{ dg-final { scan-assembler-times {str\tx30, \[x18\], #?8} 2 } }`; `{ dg-final { scan-assembler-times {ldr\tx30, \[x18, #?-8\]!} 2 } }`
- The source contains 3 explicit `return` statements, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
