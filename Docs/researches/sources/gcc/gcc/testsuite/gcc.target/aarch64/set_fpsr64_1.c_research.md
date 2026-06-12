# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/set_fpsr64_1.c

## Purpose
- AArch64 target-specific test coverage for `set_fpsr64_1.c`. It centers on top-level functions `set_fpsr64`; key operations through `__builtin_aarch64_set_fpsr64`; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `set_fpsr64`
- Referenced external or forward-declared functions: `__builtin_aarch64_set_fpsr64`
- Compiler builtins or ACLE intrinsics under test: `__builtin_aarch64_set_fpsr64`

## Control Flow
- Function bodies are straight-line wrappers or small expressions; they exist to trigger specific AArch64 lowering paths and let the harness inspect the generated output.

## Dependencies
- Harness-supplied build flags: `{ dg-options "-O2" }`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Touches GCC internal builtin expansion through `__builtin_aarch64_set_fpsr64`.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.
- Builtin-focused cases are sensitive to optimization level and middle-end canonicalization, because different but equivalent trees may avoid the expected expansion path.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-options "-O2" }`; `{ dg-final { scan-assembler-times {\tmsr\tfpsr, x0\n} 1 } }`
- Post-build validation relies on: `{ dg-final { scan-assembler-times {\tmsr\tfpsr, x0\n} 1 } }`
- The source contains 1 explicit `return` statement, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
