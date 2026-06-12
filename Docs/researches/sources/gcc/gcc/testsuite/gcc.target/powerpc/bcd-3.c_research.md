# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/bcd-3.c

## Purpose
- This file is a GCC target testsuite case for the PowerPC backend, including ISA-specific builtins and code generation. It runs in `compile { target { powerpc*-*-linux* && lp64 } }` mode and concentrates on BCD builtin lowering and instruction selection.
- The active test flags are `-mdejagnu-cpu=power8 -mvsx -O2`, so the behavior being checked is tied to a specific optimization/ISA configuration.
- The concrete surface under test is the code in `do_add_lt`, `do_add_eq`, `do_add_gt`, `do_add_ov`, `do_sub_lt`, `do_sub_eq`, and 4 more.

## Important APIs/data structures
- Functions defined in the file: `do_add_lt`, `do_add_eq`, `do_add_gt`, `do_add_ov`, `do_sub_lt`, `do_sub_eq`, `do_sub_gt`, `do_sub_ge`, and 2 more.
- Declared types and vector forms: `vector_128_t`, `scalar_128_t`, `scalar_64_t`.
- Macros and compile-time constants: none.
- Builtins, intrinsics, or special runtime hooks: `__builtin_bcdadd`, `__builtin_bcdadd_lt`, `__builtin_bcdadd_eq`, `__builtin_bcdadd_gt`, `__builtin_bcdadd_ov`, `__builtin_bcdsub`, `__builtin_bcdsub_lt`, `__builtin_bcdsub_eq`, and 5 more.
- Included headers or source fragments: `<altivec.h>`; file-scope globals/constants: `scalar_64_t`.

## Control flow
- The operational flow is spread across 10 function(s): `do_add_lt`, `do_add_eq`, `do_add_gt`, `do_add_ov`, `do_sub_lt`, `do_sub_eq`, `do_sub_gt`, `do_sub_ge`, and 2 more.
- Source-level branching/iteration is limited but present: `if` appears 10 time(s), `for` 0 time(s), and `while` 0 time(s).

## Dependencies
- Direct source dependencies: headers/fragments `<altivec.h>` and external symbols none.
- Test-harness dependencies from DejaGnu directives: dg-require-effective-target: powerpc_vsx, dg-skip-if: { powerpc*-*-darwin* }.
- Backend-specific lowering depends on compiler support for `__builtin_bcdadd`, `__builtin_bcdadd_lt`, `__builtin_bcdadd_eq`, `__builtin_bcdadd_gt`, `__builtin_bcdadd_ov`, `__builtin_bcdsub`, `__builtin_bcdsub_lt`, `__builtin_bcdsub_eq`, and 4 more.

## Integration points
- The file integrates with GCC through `gcc.target/powerpc` target-specific expectations; any backend change that affects instruction names, ABI lowering, or builtin expansion can flip this test.
- Integration with the assembler output validator is explicit: `{ scan-assembler-times "bcdadd\[.\] " 4 }`, `{ scan-assembler-times "bcdsub\[.\] " 6 }`, `{ scan-assembler-not "bl __builtin" }`, `{ scan-assembler-not "mtvsr" }`, `{ scan-assembler-not "mfvsr" }`, and 6 more.
- It also sits on the builtin front-end to backend boundary through `__builtin_bcdadd`, `__builtin_bcdadd_lt`, `__builtin_bcdadd_eq`, `__builtin_bcdadd_gt`, `__builtin_bcdadd_ov`, `__builtin_bcdsub`, and 6 more.

## Risks
- The main maintenance risk is brittleness: exact assembler regexes can fail after harmless instruction renaming, scheduling changes, or alternative-but-correct expansions.
- The test is configuration-sensitive; changing optimization level, CPU/SM selection, or target feature flags may legitimately change the generated form.
- Pure compile/assemble coverage does not prove runtime semantics, so a backend could still generate a wrong-but-pattern-matching sequence.

## Test/build signals
- Mode and flags: `dg-do` -> `compile { target { powerpc*-*-linux* && lp64 } }`; options -> `-mdejagnu-cpu=power8 -mvsx -O2`.
- Target gating: required effective targets `powerpc_vsx`; skip/xfail clauses `{ powerpc*-*-darwin* }`.
- End-of-test checks: `{ scan-assembler-times "bcdadd\[.\] " 4 }`, `{ scan-assembler-times "bcdsub\[.\] " 6 }`, `{ scan-assembler-not "bl __builtin" }`, `{ scan-assembler-not "mtvsr" }`, `{ scan-assembler-not "mfvsr" }`, `{ scan-assembler-not "lvx" }`, and 5 more.
- The dominant signal is static: success means the file compiles/assembles and the post-pass regex checks match the generated output.
