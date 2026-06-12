# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/altivec-6.c

## Purpose
- This file is a GCC target testsuite case for the PowerPC backend, including ISA-specific builtins and code generation. It runs in `compile { target powerpc*-*-* }` mode and concentrates on AltiVec/VMX language support, builtins, vector semantics, and instruction selection.
- The active test flags are `-maltivec -O0 -Wall -Wno-deprecated`, so the behavior being checked is tied to a specific optimization/ISA configuration.
- The concrete surface under test is the code in `b`.

## Important APIs/data structures
- Functions defined in the file: `b`.
- Declared types and vector forms: `vector signed`, `vector float`, `vector unsigned`.
- Macros and compile-time constants: none.
- Builtins, intrinsics, or special runtime hooks: none.
- Included headers or source fragments: `<altivec.h>`; file-scope globals/constants: `i`, `j`, `s`, `t`, `c`, `d`, `f`, `g`, and 4 more.

## Control flow
- The operational flow is spread across 1 function(s): `b`.
- The generated program shape is almost entirely straight-line, which makes the assembly scans easier to attribute to a single idiom.

## Dependencies
- Direct source dependencies: headers/fragments `<altivec.h>` and external symbols none.
- Test-harness dependencies from DejaGnu directives: dg-require-effective-target: powerpc_altivec.
- The dependency surface is mostly the target backend itself rather than a large library stack.

## Integration points
- The file integrates with GCC through `gcc.target/powerpc` target-specific expectations; any backend change that affects instruction names, ABI lowering, or builtin expansion can flip this test.

## Risks
- The main maintenance risk is brittleness: exact assembler regexes can fail after harmless instruction renaming, scheduling changes, or alternative-but-correct expansions.
- The test is configuration-sensitive; changing optimization level, CPU/SM selection, or target feature flags may legitimately change the generated form.

## Test/build signals
- Mode and flags: `dg-do` -> `compile { target powerpc*-*-* }`; options -> `-maltivec -O0 -Wall -Wno-deprecated`.
- Target gating: required effective targets `powerpc_altivec`; skip/xfail clauses none.
- End-of-test checks: none.
- The dominant signal is static: success means the file compiles/assembles and the post-pass regex checks match the generated output.
