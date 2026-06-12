# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sdiv_costs_1.c

## Purpose
- AArch64 target-specific test coverage for `sdiv_costs_1.c`; the source comment describes it as both sdiv and udiv can be used here, so prefer udiv.. It centers on top-level functions `f1`, `f2`, `f3`, `f5`, and others; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `f1`, `f2`, `f3`, `f5`, `f4`, `f6`

## Control Flow
- Function bodies are straight-line wrappers or small expressions; they exist to trigger specific AArch64 lowering paths and let the harness inspect the generated output.
- The functions are intentionally independent, so each one isolates a separate pattern, operand shape, or ABI transition for the backend to lower.

## Dependencies
- Harness-supplied build flags: `{ dg-options "-O3" }`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-options "-O3" }`; `{ dg-final { scan-assembler-times "udiv\tw\[0-9\]+, w\[0-9\]+" 4 } }`; `{ dg-final { scan-assembler-times "sdiv\tw\[0-9\]+, w\[0-9\]+" 2 } }`
- Post-build validation relies on: `{ dg-final { scan-assembler-times "udiv\tw\[0-9\]+, w\[0-9\]+" 4 } }`; `{ dg-final { scan-assembler-times "sdiv\tw\[0-9\]+, w\[0-9\]+" 2 } }`
- The source contains 6 explicit `return` statements, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
