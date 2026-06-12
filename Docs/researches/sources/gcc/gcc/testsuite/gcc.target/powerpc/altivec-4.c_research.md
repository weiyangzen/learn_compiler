# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/altivec-4.c

## Purpose
- This file is a GCC target testsuite case for the PowerPC backend, including ISA-specific builtins and code generation. It runs in `compile { target powerpc*-*-* }` mode and concentrates on AltiVec/VMX language support, builtins, vector semantics, and instruction selection.
- The active test flags are `-maltivec -O0 -Wall`, so the behavior being checked is tied to a specific optimization/ISA configuration.
- The concrete surface under test is the code in `b`.

## Important APIs/data structures
- Functions defined in the file: `b`.
- Declared types and vector forms: `vector __attribute__`, `vector x`, `vector signed`, `vector float`, `vector unsigned`.
- Macros and compile-time constants: `vector`.
- Builtins, intrinsics, or special runtime hooks: `__builtin_altivec_vadduwm`, `__builtin_altivec_vcmpbfp_p`, `__builtin_altivec_vcmpeqfp_p`, `__builtin_altivec_vcmpequb_p`, `__builtin_altivec_vcmpequh_p`, `__builtin_altivec_vcmpequw_p`, `__builtin_altivec_vcmpgefp_p`, `__builtin_altivec_vcmpgtfp_p`, and 26 more.
- Included headers or source fragments: none; file-scope globals/constants: `x`, `y`, `z`, `i`, `j`, `s`, `t`, `c`, and 7 more.

## Control flow
- The operational flow is spread across 1 function(s): `b`.
- The generated program shape is almost entirely straight-line, which makes the assembly scans easier to attribute to a single idiom.

## Dependencies
- Direct source dependencies: headers/fragments none and external symbols none.
- Test-harness dependencies from DejaGnu directives: dg-require-effective-target: powerpc_altivec.
- Backend-specific lowering depends on compiler support for `__builtin_altivec_vadduwm`, `__builtin_altivec_vcmpbfp_p`, `__builtin_altivec_vcmpeqfp_p`, `__builtin_altivec_vcmpequb_p`, `__builtin_altivec_vcmpequh_p`, `__builtin_altivec_vcmpequw_p`, `__builtin_altivec_vcmpgefp_p`, `__builtin_altivec_vcmpgtfp_p`, and 26 more.

## Integration points
- The file integrates with GCC through `gcc.target/powerpc` target-specific expectations; any backend change that affects instruction names, ABI lowering, or builtin expansion can flip this test.
- It also sits on the builtin front-end to backend boundary through `__builtin_altivec_vadduwm`, `__builtin_altivec_vcmpbfp_p`, `__builtin_altivec_vcmpeqfp_p`, `__builtin_altivec_vcmpequb_p`, `__builtin_altivec_vcmpequh_p`, `__builtin_altivec_vcmpequw_p`, and 28 more.

## Risks
- The main maintenance risk is brittleness: exact assembler regexes can fail after harmless instruction renaming, scheduling changes, or alternative-but-correct expansions.
- The test is configuration-sensitive; changing optimization level, CPU/SM selection, or target feature flags may legitimately change the generated form.

## Test/build signals
- Mode and flags: `dg-do` -> `compile { target powerpc*-*-* }`; options -> `-maltivec -O0 -Wall`.
- Target gating: required effective targets `powerpc_altivec`; skip/xfail clauses none.
- End-of-test checks: none.
- The dominant signal is static: success means the file compiles/assembles and the post-pass regex checks match the generated output.
