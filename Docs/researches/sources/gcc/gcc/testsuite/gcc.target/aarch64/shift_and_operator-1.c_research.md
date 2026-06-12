# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/shift_and_operator-1.c

## Purpose
- AArch64 target-specific test coverage for `shift_and_operator-1.c`. It centers on top-level functions `f`, `f0`, `f1`; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `f`, `f0`, `f1`

## Control Flow
- Function bodies are straight-line wrappers or small expressions; they exist to trigger specific AArch64 lowering paths and let the harness inspect the generated output.
- The functions are intentionally independent, so each one isolates a separate pattern, operand shape, or ABI transition for the backend to lower.

## Dependencies
- Harness-supplied build flags: `{ dg-options "-O2" }`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.

## Test/Build Signals
- DejaGnu directives: `{ dg-options "-O2" }`; `{ dg-do compile }`; `{ dg-final { scan-assembler-times "lsr\\tw\[0-9\]+" 0 } }`; `{ dg-final { scan-assembler-times "lsr 8" 3 } }`; `{ dg-final { scan-assembler-times "eor\\tw\[0-9\]+" 1 } }`; `{ dg-final { scan-assembler-times "add\\tw\[0-9\]+" 1 } }`; `{ dg-final { scan-assembler-times "orr\\tw\[0-9\]+" 1 } }`
- Post-build validation relies on: `{ dg-final { scan-assembler-times "lsr\\tw\[0-9\]+" 0 } }`; `{ dg-final { scan-assembler-times "lsr 8" 3 } }`; `{ dg-final { scan-assembler-times "eor\\tw\[0-9\]+" 1 } }`; `{ dg-final { scan-assembler-times "add\\tw\[0-9\]+" 1 } }`; `{ dg-final { scan-assembler-times "orr\\tw\[0-9\]+" 1 } }`
- The source contains 3 explicit `return` statements, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
