# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/rotate.c

## Purpose
- This file is a GCC target testsuite case for GCC's NVPTX backend and PTX code generation. It runs in `assemble` mode and concentrates on rotate idiom lowering and masked rotate semantics.
- The active test flags are `-O2 -save-temps -misa=sm_35`, so the behavior being checked is tied to a specific optimization/ISA configuration.
- The concrete surface under test is the code in `rotl`, `rotr`.

## Important APIs/data structures
- Functions defined in the file: `rotl`, `rotr`.
- Declared types and vector forms: none.
- Macros and compile-time constants: `MASK`.
- Builtins, intrinsics, or special runtime hooks: none.
- Included headers or source fragments: none; file-scope globals/constants: none.

## Control flow
- The operational flow is spread across 2 function(s): `rotl`, `rotr`.
- The generated program shape is almost entirely straight-line, which makes the assembly scans easier to attribute to a single idiom.

## Dependencies
- Direct source dependencies: headers/fragments none and external symbols none.
- Test-harness dependencies from DejaGnu directives: none beyond the default target harness.
- The dependency surface is mostly the target backend itself rather than a large library stack.

## Integration points
- The file integrates with GCC through `gcc.target/nvptx` target-specific expectations; any backend change that affects instruction names, ABI lowering, or builtin expansion can flip this test.
- Integration with the assembler output validator is explicit: `{ scan-assembler-times "shf.l.wrap.b32" 1 }`, `{ scan-assembler-times "shf.r.wrap.b32" 1 }`, `{ scan-assembler-not "and.b32" }`.

## Risks
- The main maintenance risk is brittleness: exact assembler regexes can fail after harmless instruction renaming, scheduling changes, or alternative-but-correct expansions.
- The test is configuration-sensitive; changing optimization level, CPU/SM selection, or target feature flags may legitimately change the generated form.
- Pure compile/assemble coverage does not prove runtime semantics, so a backend could still generate a wrong-but-pattern-matching sequence.

## Test/build signals
- Mode and flags: `dg-do` -> `assemble`; options -> `-O2 -save-temps -misa=sm_35`.
- Target gating: required effective targets none; skip/xfail clauses none.
- End-of-test checks: `{ scan-assembler-times "shf.l.wrap.b32" 1 }`, `{ scan-assembler-times "shf.r.wrap.b32" 1 }`, `{ scan-assembler-not "and.b32" }`.
- The dominant signal is static: success means the file compiles/assembles and the post-pass regex checks match the generated output.
