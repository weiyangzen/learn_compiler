# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/atomic_load_store-p8.c

## Purpose
- This file is a GCC target testsuite case for the PowerPC backend, including ISA-specific builtins and code generation. It runs in `compile { target { powerpc*-*-* && lp64 } }` mode and concentrates on atomic builtin lowering and memory-order code generation.
- The active test flags are `-mdejagnu-cpu=power8 -mvsx -O2`, so the behavior being checked is tied to a specific optimization/ISA configuration.
- The concrete surface under test is the code in `atomic_load_128_relaxed`, `atomic_store_128_relaxed`.

## Important APIs/data structures
- Functions defined in the file: `atomic_load_128_relaxed`, `atomic_store_128_relaxed`.
- Declared types and vector forms: none.
- Macros and compile-time constants: none.
- Builtins, intrinsics, or special runtime hooks: `__atomic_load_n`, `__atomic_store_n`.
- Included headers or source fragments: none; file-scope globals/constants: none.

## Control flow
- The operational flow is spread across 2 function(s): `atomic_load_128_relaxed`, `atomic_store_128_relaxed`.
- The generated program shape is almost entirely straight-line, which makes the assembly scans easier to attribute to a single idiom.

## Dependencies
- Direct source dependencies: headers/fragments none and external symbols none.
- Test-harness dependencies from DejaGnu directives: dg-require-effective-target: powerpc_vsx, dg-skip-if: { powerpc*-*-darwin* }.
- The dependency surface is mostly the target backend itself rather than a large library stack.

## Integration points
- The file integrates with GCC through `gcc.target/powerpc` target-specific expectations; any backend change that affects instruction names, ABI lowering, or builtin expansion can flip this test.
- Integration with the assembler output validator is explicit: `{ scan-assembler-times "lq" 1 }`, `{ scan-assembler-times "stq" 1 }`, `{ scan-assembler-not "bl __atomic" }`, `{ scan-assembler-not "lqarx" }`, `{ scan-assembler-not "stqcx" }`.

## Risks
- The main maintenance risk is brittleness: exact assembler regexes can fail after harmless instruction renaming, scheduling changes, or alternative-but-correct expansions.
- The test is configuration-sensitive; changing optimization level, CPU/SM selection, or target feature flags may legitimately change the generated form.
- Pure compile/assemble coverage does not prove runtime semantics, so a backend could still generate a wrong-but-pattern-matching sequence.

## Test/build signals
- Mode and flags: `dg-do` -> `compile { target { powerpc*-*-* && lp64 } }`; options -> `-mdejagnu-cpu=power8 -mvsx -O2`.
- Target gating: required effective targets `powerpc_vsx`; skip/xfail clauses `{ powerpc*-*-darwin* }`.
- End-of-test checks: `{ scan-assembler-times "lq" 1 }`, `{ scan-assembler-times "stq" 1 }`, `{ scan-assembler-not "bl __atomic" }`, `{ scan-assembler-not "lqarx" }`, `{ scan-assembler-not "stqcx" }`.
- The dominant signal is static: success means the file compiles/assembles and the post-pass regex checks match the generated output.
