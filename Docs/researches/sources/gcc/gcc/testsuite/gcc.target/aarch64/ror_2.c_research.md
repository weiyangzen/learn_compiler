# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/ror_2.c

## Purpose
- AArch64 target-specific test coverage for `ror_2.c`. It centers on top-level functions `ror1`, `ror2`, `ror3`, `ror4`, and others; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `ror1`, `ror2`, `ror3`, `ror4`, `and1`, `and2`, `and3`, `bic1`, `bic2`, `bic3`, and additional helpers
- Referenced external or forward-declared functions: `ROR`
- Macro-level contract: `#define ROR(X,Y) ((X >> Y) | (X << (32 - Y)))`

## Control Flow
- Function bodies are straight-line wrappers or small expressions; they exist to trigger specific AArch64 lowering paths and let the harness inspect the generated output.
- The functions are intentionally independent, so each one isolates a separate pattern, operand shape, or ABI transition for the backend to lower.

## Dependencies
- Harness-supplied build flags: `{ dg-options "-O2 --save-temps" }`
- Referenced call targets or helper APIs: `ROR`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.

## Test/Build Signals
- DejaGnu directives: `{ dg-options "-O2 --save-temps" }`; `{ dg-do assemble }`; `{ dg-final { scan-assembler "ror\tw\[0-9\]+, w\[0-9\]+, 3\n" } }`; `{ dg-final { scan-assembler "ror\tw\[0-9\]+, w\[0-9\]+, 17\n" } }`; `{ dg-final { scan-assembler "ror\tw\[0-9\]+, w\[0-9\]+, 2\n" } }`; `{ dg-final { scan-assembler "ror\tw\[0-9\]+, w\[0-9\]+, 26\n" } }`; `{ dg-final { scan-assembler "and\tw\[0-9\]+, w\[0-9\]+, w\[0-9\]+, ror 13\n" } }`; `{ dg-final { scan-assembler "and\tw\[0-9\]+, w\[0-9\]+, w\[0-9\]+, ror 23\n" } }`; `{ dg-final { scan-assembler "and\tw\[0-9\]+, w\[0-9\]+, w\[0-9\]+, ror 12\n" } }`; `{ dg-final { scan-assembler "bic\tw\[0-9\]+, w\[0-9\]+, w\[0-9\]+, ror 11\n" } }`; additional directives omitted
- Post-build validation relies on: `{ dg-final { scan-assembler "ror\tw\[0-9\]+, w\[0-9\]+, 3\n" } }`; `{ dg-final { scan-assembler "ror\tw\[0-9\]+, w\[0-9\]+, 17\n" } }`; `{ dg-final { scan-assembler "ror\tw\[0-9\]+, w\[0-9\]+, 2\n" } }`; `{ dg-final { scan-assembler "ror\tw\[0-9\]+, w\[0-9\]+, 26\n" } }`; `{ dg-final { scan-assembler "and\tw\[0-9\]+, w\[0-9\]+, w\[0-9\]+, ror 13\n" } }`; `{ dg-final { scan-assembler "and\tw\[0-9\]+, w\[0-9\]+, w\[0-9\]+, ror 23\n" } }`; `{ dg-final { scan-assembler "and\tw\[0-9\]+, w\[0-9\]+, w\[0-9\]+, ror 12\n" } }`; `{ dg-final { scan-assembler "bic\tw\[0-9\]+, w\[0-9\]+, w\[0-9\]+, ror 11\n" } }`; additional scan rules omitted
- The source contains 28 explicit `return` statements, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
