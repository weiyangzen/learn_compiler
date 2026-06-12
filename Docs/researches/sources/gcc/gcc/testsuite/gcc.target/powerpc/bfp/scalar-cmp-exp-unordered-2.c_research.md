# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/bfp/scalar-cmp-exp-unordered-2.c

## Purpose
- This file is a GCC target testsuite case for the PowerPC backend, including ISA-specific builtins and code generation. It runs in `compile { target { powerpc*-*-* } }` mode and concentrates on Power9 BFP scalar exponent/significand builtins and their exact instruction mapping.
- The active test flags are `-mdejagnu-cpu=power8 -mvsx`, so the behavior being checked is tied to a specific optimization/ISA configuration.
- The leading source comment frames the intent as: This test should succeed on 32-bit and 64-bit configurations..
- The concrete surface under test is the code in `compare_exponents_unordered`.

## Important APIs/data structures
- Functions defined in the file: `compare_exponents_unordered`.
- Declared types and vector forms: none.
- Macros and compile-time constants: none.
- Builtins, intrinsics, or special runtime hooks: `__builtin_vec_scalar_cmp_exp_unordered`, `__builtin_vsx_scalar_cmp_exp_dp_unordered`.
- Included headers or source fragments: `<altivec.h>`; file-scope globals/constants: none.

## Control flow
- The operational flow is spread across 1 function(s): `compare_exponents_unordered`.
- The generated program shape is almost entirely straight-line, which makes the assembly scans easier to attribute to a single idiom.

## Dependencies
- Direct source dependencies: headers/fragments `<altivec.h>` and external symbols none.
- Test-harness dependencies from DejaGnu directives: dg-require-effective-target: powerpc_vsx.
- Backend-specific lowering depends on compiler support for `__builtin_vec_scalar_cmp_exp_unordered`, `__builtin_vsx_scalar_cmp_exp_dp_unordered`.

## Integration points
- The file integrates with GCC through `gcc.target/powerpc` target-specific expectations; any backend change that affects instruction names, ABI lowering, or builtin expansion can flip this test.
- It also sits on the builtin front-end to backend boundary through `__builtin_vec_scalar_cmp_exp_unordered`, `__builtin_vsx_scalar_cmp_exp_dp_unordered`.

## Risks
- The main maintenance risk is brittleness: exact assembler regexes can fail after harmless instruction renaming, scheduling changes, or alternative-but-correct expansions.
- The test is configuration-sensitive; changing optimization level, CPU/SM selection, or target feature flags may legitimately change the generated form.

## Test/build signals
- Mode and flags: `dg-do` -> `compile { target { powerpc*-*-* } }`; options -> `-mdejagnu-cpu=power8 -mvsx`.
- Target gating: required effective targets `powerpc_vsx`; skip/xfail clauses none.
- End-of-test checks: none.
- Expected diagnostics are part of the contract: `'__builtin_vsx_scalar_cmp_exp_dp_unordered' requires`.
- The dominant signal is static: success means the file compiles/assembles and the post-pass regex checks match the generated output.
