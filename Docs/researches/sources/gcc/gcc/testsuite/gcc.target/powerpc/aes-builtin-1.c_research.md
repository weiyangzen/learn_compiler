# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/aes-builtin-1.c

## Purpose
- This file is a GCC target testsuite case for the PowerPC backend, including ISA-specific builtins and code generation. It runs in `compile` mode and concentrates on AES paired/vector builtin lowering to the expected future PowerPC instructions.
- The active test flags are `-mdejagnu-cpu=future -O2`, so the behavior being checked is tied to a specific optimization/ISA configuration.
- The concrete surface under test is the code in `aes_enc_pair_0`, `aes_enc_pair_1`, `aes_enc_pair_2`, `aes_enc_pair_128`, `aes_enc_pair_192`, `aes_enc_pair_256`, and 12 more.

## Important APIs/data structures
- Functions defined in the file: `aes_enc_pair_0`, `aes_enc_pair_1`, `aes_enc_pair_2`, `aes_enc_pair_128`, `aes_enc_pair_192`, `aes_enc_pair_256`, `aes_dec_pair_0`, `aes_dec_pair_1`, and 10 more.
- Declared types and vector forms: none.
- Macros and compile-time constants: none.
- Builtins, intrinsics, or special runtime hooks: `__builtin_aes_encrypt_paired`, `__builtin_aes128_encrypt_paired`, `__builtin_aes192_encrypt_paired`, `__builtin_aes256_encrypt_paired`, `__builtin_aes_decrypt_paired`, `__builtin_aes128_decrypt_paired`, `__builtin_aes192_decrypt_paired`, `__builtin_aes256_decrypt_paired`, and 4 more.
- Included headers or source fragments: none; file-scope globals/constants: none.

## Control flow
- The operational flow is spread across 18 function(s): `aes_enc_pair_0`, `aes_enc_pair_1`, `aes_enc_pair_2`, `aes_enc_pair_128`, `aes_enc_pair_192`, `aes_enc_pair_256`, `aes_dec_pair_0`, `aes_dec_pair_1`, and 10 more.
- The generated program shape is almost entirely straight-line, which makes the assembly scans easier to attribute to a single idiom.

## Dependencies
- Direct source dependencies: headers/fragments none and external symbols none.
- Test-harness dependencies from DejaGnu directives: none beyond the default target harness.
- Backend-specific lowering depends on compiler support for `__builtin_aes_encrypt_paired`, `__builtin_aes128_encrypt_paired`, `__builtin_aes192_encrypt_paired`, `__builtin_aes256_encrypt_paired`, `__builtin_aes_decrypt_paired`, `__builtin_aes128_decrypt_paired`, `__builtin_aes192_decrypt_paired`, `__builtin_aes256_decrypt_paired`, and 4 more.

## Integration points
- The file integrates with GCC through `gcc.target/powerpc` target-specific expectations; any backend change that affects instruction names, ABI lowering, or builtin expansion can flip this test.
- Integration with the assembler output validator is explicit: `{ scan-assembler-times {\mxxaesencp\M} 3 }`, `{ scan-assembler-times {\mxxaes128encp\M} 1 }`, `{ scan-assembler-times {\mxxaes192encp\M} 1 }`, `{ scan-assembler-times {\mxxaes256encp\M} 1 }`, `{ scan-assembler-times {\mxxaesdecp\M} 3 }`, and 7 more.
- It also sits on the builtin front-end to backend boundary through `__builtin_aes_encrypt_paired`, `__builtin_aes128_encrypt_paired`, `__builtin_aes192_encrypt_paired`, `__builtin_aes256_encrypt_paired`, `__builtin_aes_decrypt_paired`, `__builtin_aes128_decrypt_paired`, and 6 more.

## Risks
- The main maintenance risk is brittleness: exact assembler regexes can fail after harmless instruction renaming, scheduling changes, or alternative-but-correct expansions.
- The test is configuration-sensitive; changing optimization level, CPU/SM selection, or target feature flags may legitimately change the generated form.
- Pure compile/assemble coverage does not prove runtime semantics, so a backend could still generate a wrong-but-pattern-matching sequence.

## Test/build signals
- Mode and flags: `dg-do` -> `compile`; options -> `-mdejagnu-cpu=future -O2`.
- Target gating: required effective targets none; skip/xfail clauses none.
- End-of-test checks: `{ scan-assembler-times {\mxxaesencp\M} 3 }`, `{ scan-assembler-times {\mxxaes128encp\M} 1 }`, `{ scan-assembler-times {\mxxaes192encp\M} 1 }`, `{ scan-assembler-times {\mxxaes256encp\M} 1 }`, `{ scan-assembler-times {\mxxaesdecp\M} 3 }`, `{ scan-assembler-times {\mxxaes128decp\M} 1 }`, and 6 more.
- The dominant signal is static: success means the file compiles/assembles and the post-pass regex checks match the generated output.
