# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/altivec-perm-1.c

## Purpose
- This file is a GCC target testsuite case for the PowerPC backend, including ISA-specific builtins and code generation. It runs in `compile` mode and concentrates on AltiVec/VMX language support, builtins, vector semantics, and instruction selection.
- The active test flags are `-O -maltivec -mno-vsx`, so the behavior being checked is tied to a specific optimization/ISA configuration.
- The concrete surface under test is the code in `b1`, `b2`, `b4`, `h1`, `h2`, `h4`, and 3 more.

## Important APIs/data structures
- Functions defined in the file: `b1`, `b2`, `b4`, `h1`, `h2`, `h4`, `l1`, `l2`, and 1 more.
- Declared types and vector forms: none.
- Macros and compile-time constants: none.
- Builtins, intrinsics, or special runtime hooks: `__builtin_shuffle`.
- Included headers or source fragments: none; file-scope globals/constants: none.

## Control flow
- The operational flow is spread across 9 function(s): `b1`, `b2`, `b4`, `h1`, `h2`, `h4`, `l1`, `l2`, and 1 more.
- The generated program shape is almost entirely straight-line, which makes the assembly scans easier to attribute to a single idiom.

## Dependencies
- Direct source dependencies: headers/fragments none and external symbols none.
- Test-harness dependencies from DejaGnu directives: dg-require-effective-target: powerpc_altivec.
- Backend-specific lowering depends on compiler support for `__builtin_shuffle`.

## Integration points
- The file integrates with GCC through `gcc.target/powerpc` target-specific expectations; any backend change that affects instruction names, ABI lowering, or builtin expansion can flip this test.
- Integration with the assembler output validator is explicit: `{ scan-assembler-not "vperm" }`, `{ scan-assembler "vspltb" }`, `{ scan-assembler "vsplth" }`, `{ scan-assembler "vspltw" }`.
- It also sits on the builtin front-end to backend boundary through `__builtin_shuffle`.

## Risks
- The main maintenance risk is brittleness: exact assembler regexes can fail after harmless instruction renaming, scheduling changes, or alternative-but-correct expansions.
- The test is configuration-sensitive; changing optimization level, CPU/SM selection, or target feature flags may legitimately change the generated form.
- Pure compile/assemble coverage does not prove runtime semantics, so a backend could still generate a wrong-but-pattern-matching sequence.

## Test/build signals
- Mode and flags: `dg-do` -> `compile`; options -> `-O -maltivec -mno-vsx`.
- Target gating: required effective targets `powerpc_altivec`; skip/xfail clauses none.
- End-of-test checks: `{ scan-assembler-not "vperm" }`, `{ scan-assembler "vspltb" }`, `{ scan-assembler "vsplth" }`, `{ scan-assembler "vspltw" }`.
- The dominant signal is static: success means the file compiles/assembles and the post-pass regex checks match the generated output.
