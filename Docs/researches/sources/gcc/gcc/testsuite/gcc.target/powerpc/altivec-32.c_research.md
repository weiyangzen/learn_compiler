# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/altivec-32.c

## Purpose
- This file is a GCC target testsuite case for the PowerPC backend, including ISA-specific builtins and code generation. It runs in `compile { target { powerpc*-*-* && lp64 } }` mode and concentrates on AltiVec/VMX language support, builtins, vector semantics, and instruction selection.
- The active test flags are `-O2 -ftree-vectorize -mdejagnu-cpu=power6 -maltivec`, so the behavior being checked is tied to a specific optimization/ISA configuration.
- The concrete surface under test is the code in `vector_floor`, `vector_ceil`, `vector_trunc`, `vector_copysign`.

## Important APIs/data structures
- Functions defined in the file: `vector_floor`, `vector_ceil`, `vector_trunc`, `vector_copysign`.
- Declared types and vector forms: none.
- Macros and compile-time constants: `SIZE`.
- Builtins, intrinsics, or special runtime hooks: `__aligned__`.
- Included headers or source fragments: none; file-scope globals/constants: none.

## Control flow
- The operational flow is spread across 4 function(s): `vector_floor`, `vector_ceil`, `vector_trunc`, `vector_copysign`.
- Source-level branching/iteration is limited but present: `if` appears 0 time(s), `for` 4 time(s), and `while` 0 time(s).

## Dependencies
- Direct source dependencies: headers/fragments none and external symbols `floorf`, `ceilf`, `truncf`, `copysignf`.
- Test-harness dependencies from DejaGnu directives: dg-require-effective-target: powerpc_altivec, dg-skip-if: { powerpc*-*-darwin* }.
- The dependency surface is mostly the target backend itself rather than a large library stack.

## Integration points
- The file integrates with GCC through `gcc.target/powerpc` target-specific expectations; any backend change that affects instruction names, ABI lowering, or builtin expansion can flip this test.
- Integration with the assembler output validator is explicit: `{ scan-assembler "vsel" }`, `{ scan-assembler "vrfim" }`, `{ scan-assembler "vrfip" }`, `{ scan-assembler "vrfiz" }`.

## Risks
- The main maintenance risk is brittleness: exact assembler regexes can fail after harmless instruction renaming, scheduling changes, or alternative-but-correct expansions.
- The test is configuration-sensitive; changing optimization level, CPU/SM selection, or target feature flags may legitimately change the generated form.
- Pure compile/assemble coverage does not prove runtime semantics, so a backend could still generate a wrong-but-pattern-matching sequence.

## Test/build signals
- Mode and flags: `dg-do` -> `compile { target { powerpc*-*-* && lp64 } }`; options -> `-O2 -ftree-vectorize -mdejagnu-cpu=power6 -maltivec`.
- Target gating: required effective targets `powerpc_altivec`; skip/xfail clauses `{ powerpc*-*-darwin* }`.
- End-of-test checks: `{ scan-assembler "vsel" }`, `{ scan-assembler "vrfim" }`, `{ scan-assembler "vrfip" }`, `{ scan-assembler "vrfiz" }`.
- The dominant signal is static: success means the file compiles/assembles and the post-pass regex checks match the generated output.
