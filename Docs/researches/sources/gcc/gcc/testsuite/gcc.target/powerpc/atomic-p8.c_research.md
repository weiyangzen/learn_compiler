# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/atomic-p8.c

## Purpose
- This file is a GCC target testsuite case for the PowerPC backend, including ISA-specific builtins and code generation. It runs in `compile { target { powerpc*-*-* && lp64 } }` mode and concentrates on atomic builtin lowering and memory-order code generation.
- The active test flags are `-mdejagnu-cpu=power8 -mvsx -O2`, so the behavior being checked is tied to a specific optimization/ISA configuration.
- The leading source comment frames the intent as: As since PR59448 GCC promotes consume to acquire, the expected isync count is 25 rather than 20..
- The concrete surface under test is the code in `char_fetch_add_relaxed`, `char_fetch_sub_consume`, `char_fetch_and_acquire`, `char_fetch_ior_release`, `char_fetch_xor_acq_rel`, `char_fetch_nand_seq_cst`, and 29 more.

## Important APIs/data structures
- Functions defined in the file: `char_fetch_add_relaxed`, `char_fetch_sub_consume`, `char_fetch_and_acquire`, `char_fetch_ior_release`, `char_fetch_xor_acq_rel`, `char_fetch_nand_seq_cst`, `char_val_compare_and_swap`, `short_fetch_add_relaxed`, and 27 more.
- Declared types and vector forms: none.
- Macros and compile-time constants: none.
- Builtins, intrinsics, or special runtime hooks: `__atomic_fetch_add`, `__atomic_fetch_sub`, `__atomic_fetch_and`, `__atomic_fetch_or`, `__atomic_fetch_xor`, `__atomic_fetch_nand`, `__sync_val_compare_and_swap`.
- Included headers or source fragments: none; file-scope globals/constants: none.

## Control flow
- The operational flow is spread across 35 function(s): `char_fetch_add_relaxed`, `char_fetch_sub_consume`, `char_fetch_and_acquire`, `char_fetch_ior_release`, `char_fetch_xor_acq_rel`, `char_fetch_nand_seq_cst`, `char_val_compare_and_swap`, `short_fetch_add_relaxed`, and 27 more.
- The generated program shape is almost entirely straight-line, which makes the assembly scans easier to attribute to a single idiom.

## Dependencies
- Direct source dependencies: headers/fragments none and external symbols none.
- Test-harness dependencies from DejaGnu directives: dg-require-effective-target: powerpc_vsx, dg-skip-if: { powerpc*-*-darwin* }.
- The dependency surface is mostly the target backend itself rather than a large library stack.

## Integration points
- The file integrates with GCC through `gcc.target/powerpc` target-specific expectations; any backend change that affects instruction names, ABI lowering, or builtin expansion can flip this test.
- Integration with the assembler output validator is explicit: `{ scan-assembler-times "lbarx" 7 }`, `{ scan-assembler-times "lharx" 7 }`, `{ scan-assembler-times "lwarx" 7 }`, `{ scan-assembler-times "ldarx" 7 }`, `{ scan-assembler-times "lqarx" 7 }`, and 13 more.

## Risks
- The main maintenance risk is brittleness: exact assembler regexes can fail after harmless instruction renaming, scheduling changes, or alternative-but-correct expansions.
- The test is configuration-sensitive; changing optimization level, CPU/SM selection, or target feature flags may legitimately change the generated form.
- Pure compile/assemble coverage does not prove runtime semantics, so a backend could still generate a wrong-but-pattern-matching sequence.

## Test/build signals
- Mode and flags: `dg-do` -> `compile { target { powerpc*-*-* && lp64 } }`; options -> `-mdejagnu-cpu=power8 -mvsx -O2`.
- Target gating: required effective targets `powerpc_vsx`; skip/xfail clauses `{ powerpc*-*-darwin* }`.
- End-of-test checks: `{ scan-assembler-times "lbarx" 7 }`, `{ scan-assembler-times "lharx" 7 }`, `{ scan-assembler-times "lwarx" 7 }`, `{ scan-assembler-times "ldarx" 7 }`, `{ scan-assembler-times "lqarx" 7 }`, `{ scan-assembler-times "stbcx" 7 }`, and 12 more.
- The dominant signal is static: success means the file compiles/assembles and the post-pass regex checks match the generated output.
