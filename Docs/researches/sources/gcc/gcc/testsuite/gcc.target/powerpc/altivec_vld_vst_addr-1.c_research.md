# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/altivec_vld_vst_addr-1.c

## Purpose
- This file is a GCC target testsuite case for the PowerPC backend, including ISA-specific builtins and code generation. It runs in `compile/assemble` mode and concentrates on AltiVec/VMX language support, builtins, vector semantics, and instruction selection.
- The active test flags are `-maltivec`, so the behavior being checked is tied to a specific optimization/ISA configuration.
- The leading source comment frames the intent as: Test vec_ld and vec_st can support both scalar and vector type address points, the list is: - address of unsigned char/short/int - address of signed char/short/int - address of....
- The concrete surface under test is the code in `test_vld_scalar_uc`, `test_vld_scalar_us`, `test_vld_scalar_ui`, `test_vld_scalar_sc`, `test_vld_scalar_ss`, `test_vld_scalar_si`, and 22 more.

## Important APIs/data structures
- Functions defined in the file: `test_vld_scalar_uc`, `test_vld_scalar_us`, `test_vld_scalar_ui`, `test_vld_scalar_sc`, `test_vld_scalar_ss`, `test_vld_scalar_si`, `test_vld_scalar_f`, `test_vld_vector_uc`, and 20 more.
- Declared types and vector forms: `vector
   type`, `vector unsigned`, `vector signed`, `vector float`, `vector type`.
- Macros and compile-time constants: none.
- Builtins, intrinsics, or special runtime hooks: `__builtin_vec_ld`, `__builtin_vec_st`.
- Included headers or source fragments: `<altivec.h>`; file-scope globals/constants: none.

## Control flow
- The operational flow is spread across 28 function(s): `test_vld_scalar_uc`, `test_vld_scalar_us`, `test_vld_scalar_ui`, `test_vld_scalar_sc`, `test_vld_scalar_ss`, `test_vld_scalar_si`, `test_vld_scalar_f`, `test_vld_vector_uc`, and 20 more.
- The generated program shape is almost entirely straight-line, which makes the assembly scans easier to attribute to a single idiom.

## Dependencies
- Direct source dependencies: headers/fragments `<altivec.h>` and external symbols none.
- Test-harness dependencies from DejaGnu directives: dg-require-effective-target: powerpc_altivec.
- Backend-specific lowering depends on compiler support for `__builtin_vec_ld`, `__builtin_vec_st`.

## Integration points
- The file integrates with GCC through `gcc.target/powerpc` target-specific expectations; any backend change that affects instruction names, ABI lowering, or builtin expansion can flip this test.
- It also sits on the builtin front-end to backend boundary through `__builtin_vec_ld`, `__builtin_vec_st`.

## Risks
- The main maintenance risk is brittleness: exact assembler regexes can fail after harmless instruction renaming, scheduling changes, or alternative-but-correct expansions.
- The test is configuration-sensitive; changing optimization level, CPU/SM selection, or target feature flags may legitimately change the generated form.

## Test/build signals
- Mode and flags: `dg-do` -> none; options -> `-maltivec`.
- Target gating: required effective targets `powerpc_altivec`; skip/xfail clauses none.
- End-of-test checks: none.
- The dominant signal is static: success means the file compiles/assembles and the post-pass regex checks match the generated output.
