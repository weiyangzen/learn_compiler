# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/return_address_sign_builtin.c

## Purpose
- pointer-authentication return-address signing coverage; the source comment describes it as the correct pauth instruction should be generated no matter the return address signing key/scope specified in the options.. It centers on top-level functions `foo`; key operations through `__builtin_aarch64_pacia1716`, `__builtin_aarch64_pacib1716`, `__builtin_aarch64_autia1716`, `__builtin_aarch64_autib1716`; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `foo`
- Referenced external or forward-declared functions: `__builtin_aarch64_pacia1716`, `__builtin_aarch64_pacib1716`, `__builtin_aarch64_autia1716`, `__builtin_aarch64_autib1716`
- Compiler builtins or ACLE intrinsics under test: `__builtin_aarch64_pacia1716`, `__builtin_aarch64_pacib1716`, `__builtin_aarch64_autia1716`, `__builtin_aarch64_autib1716`

## Control Flow
- Function bodies are straight-line wrappers or small expressions; they exist to trigger specific AArch64 lowering paths and let the harness inspect the generated output.

## Dependencies
- Harness-supplied build flags: `{ dg-options "-mbranch-protection=pac-ret+leaf+b-key" }`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Touches GCC internal builtin expansion through `__builtin_aarch64_pacia1716`, `__builtin_aarch64_pacib1716`, `__builtin_aarch64_autia1716`, `__builtin_aarch64_autib1716`.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.
- Builtin-focused cases are sensitive to optimization level and middle-end canonicalization, because different but equivalent trees may avoid the expected expansion path.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-options "-mbranch-protection=pac-ret+leaf+b-key" }`; `{ dg-final { scan-assembler-times "pacia1716" 1 } }`; `{ dg-final { scan-assembler-times "pacib1716" 1 } }`; `{ dg-final { scan-assembler-times "autia1716" 1 } }`; `{ dg-final { scan-assembler-times "autib1716" 1 } }`
- Post-build validation relies on: `{ dg-final { scan-assembler-times "pacia1716" 1 } }`; `{ dg-final { scan-assembler-times "pacib1716" 1 } }`; `{ dg-final { scan-assembler-times "autia1716" 1 } }`; `{ dg-final { scan-assembler-times "autib1716" 1 } }`
