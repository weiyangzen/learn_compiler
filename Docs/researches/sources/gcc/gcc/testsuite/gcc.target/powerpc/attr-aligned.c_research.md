# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/attr-aligned.c

## Purpose
- This file is a GCC target testsuite case for the PowerPC backend, including ISA-specific builtins and code generation. It runs in `compile` mode and concentrates on alignment attributes and their effect on generated code.
- The active test flags are `-Wno-pedantic -ftrack-macro-expansion=0`, so the behavior being checked is tied to a specific optimization/ISA configuration.
- The concrete surface under test is the code in `f`, `f_`, `f0`, `f1`, `f2`, `f4`, and 3 more.

## Important APIs/data structures
- Functions defined in the file: `f`, `f_`, `f0`, `f1`, `f2`, `f4`, `f8`, `f16`, and 1 more.
- Declared types and vector forms: none.
- Macros and compile-time constants: `ASSERT`, `ALIGN`, `alignof`, `HAS_ALIGN`, `MINALIGN`, `MAXALIGN`.
- Builtins, intrinsics, or special runtime hooks: `__builtin_has_attribute`, `__alignof__`, `__aligned__`.
- Included headers or source fragments: none; file-scope globals/constants: none.

## Control flow
- The operational flow is spread across 9 function(s): `f`, `f_`, `f0`, `f1`, `f2`, `f4`, `f8`, `f16`, and 1 more.
- The generated program shape is almost entirely straight-line, which makes the assembly scans easier to attribute to a single idiom.

## Dependencies
- Direct source dependencies: headers/fragments none and external symbols none.
- Test-harness dependencies from DejaGnu directives: none beyond the default target harness.
- Backend-specific lowering depends on compiler support for `__builtin_has_attribute`.

## Integration points
- The file integrates with GCC through `gcc.target/powerpc` target-specific expectations; any backend change that affects instruction names, ABI lowering, or builtin expansion can flip this test.
- It also sits on the builtin front-end to backend boundary through `__builtin_has_attribute`.

## Risks
- The main maintenance risk is brittleness: exact assembler regexes can fail after harmless instruction renaming, scheduling changes, or alternative-but-correct expansions.
- The test is configuration-sensitive; changing optimization level, CPU/SM selection, or target feature flags may legitimately change the generated form.

## Test/build signals
- Mode and flags: `dg-do` -> `compile`; options -> `-Wno-pedantic -ftrack-macro-expansion=0`.
- Target gating: required effective targets none; skip/xfail clauses none.
- End-of-test checks: none.
- Expected diagnostics are part of the contract: `requested alignment .0. is not a positive power of 2`.
- The dominant signal is static: success means the file compiles/assembles and the post-pass regex checks match the generated output.
