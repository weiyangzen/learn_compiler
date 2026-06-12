# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/altivec-37.c

## Purpose
- This file is a GCC target testsuite case for the PowerPC backend, including ISA-specific builtins and code generation. It runs in `compile { target powerpc*-*-* }` mode and concentrates on AltiVec/VMX language support, builtins, vector semantics, and instruction selection.
- The active test flags are `-mvsx`, `-mdejagnu-cpu=power8" { target { ! has_arch_pwr8 } }`, so the behavior being checked is tied to a specific optimization/ISA configuration.
- The concrete surface under test is the code in `main`.

## Important APIs/data structures
- Functions defined in the file: `main`.
- Declared types and vector forms: `vector bool`, `vector signed`.
- Macros and compile-time constants: none.
- Builtins, intrinsics, or special runtime hooks: `__builtin_altivec_vupkhsw`, `__builtin_altivec_vupklsw`.
- Included headers or source fragments: `<altivec.h>`; file-scope globals/constants: `vecubi`, `vecublli`, `vecsi`, `vecslli`.

## Control flow
- The operational flow is spread across 1 function(s): `main`.
- The generated program shape is almost entirely straight-line, which makes the assembly scans easier to attribute to a single idiom.

## Dependencies
- Direct source dependencies: headers/fragments `<altivec.h>` and external symbols none.
- Test-harness dependencies from DejaGnu directives: dg-require-effective-target: powerpc_vsx.
- Backend-specific lowering depends on compiler support for `__builtin_altivec_vupkhsw`, `__builtin_altivec_vupklsw`.

## Integration points
- The file integrates with GCC through `gcc.target/powerpc` target-specific expectations; any backend change that affects instruction names, ABI lowering, or builtin expansion can flip this test.
- Integration with the assembler output validator is explicit: `{ scan-assembler-times "vupklsw" 2 }`, `{ scan-assembler-times "vupkhsw" 2 }`.
- It also sits on the builtin front-end to backend boundary through `__builtin_altivec_vupkhsw`, `__builtin_altivec_vupklsw`.

## Risks
- The main maintenance risk is brittleness: exact assembler regexes can fail after harmless instruction renaming, scheduling changes, or alternative-but-correct expansions.
- The test is configuration-sensitive; changing optimization level, CPU/SM selection, or target feature flags may legitimately change the generated form.
- Pure compile/assemble coverage does not prove runtime semantics, so a backend could still generate a wrong-but-pattern-matching sequence.

## Test/build signals
- Mode and flags: `dg-do` -> `compile { target powerpc*-*-* }`; options -> `-mvsx`, `-mdejagnu-cpu=power8" { target { ! has_arch_pwr8 } }`.
- Target gating: required effective targets `powerpc_vsx`; skip/xfail clauses none.
- End-of-test checks: `{ scan-assembler-times "vupklsw" 2 }`, `{ scan-assembler-times "vupkhsw" 2 }`.
- The dominant signal is static: success means the file compiles/assembles and the post-pass regex checks match the generated output.
