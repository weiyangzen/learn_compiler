# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/bcd-1.c

## Purpose
- This file is a GCC target testsuite case for the PowerPC backend, including ISA-specific builtins and code generation. It runs in `compile { target { powerpc*-*-linux* } }` mode and concentrates on BCD builtin lowering and instruction selection.
- The active test flags are `-mdejagnu-cpu=power7 -O2`, so the behavior being checked is tied to a specific optimization/ISA configuration.
- The concrete surface under test is the code in `to_bcd`, `from_bcd`, `bcd_arith`.

## Important APIs/data structures
- Functions defined in the file: `to_bcd`, `from_bcd`, `bcd_arith`.
- Declared types and vector forms: none.
- Macros and compile-time constants: none.
- Builtins, intrinsics, or special runtime hooks: `__builtin_cdtbcd`, `__builtin_cbcdtd`, `__builtin_addg6s`.
- Included headers or source fragments: none; file-scope globals/constants: none.

## Control flow
- The operational flow is spread across 3 function(s): `to_bcd`, `from_bcd`, `bcd_arith`.
- The generated program shape is almost entirely straight-line, which makes the assembly scans easier to attribute to a single idiom.

## Dependencies
- Direct source dependencies: headers/fragments none and external symbols none.
- Test-harness dependencies from DejaGnu directives: dg-require-effective-target: powerpc_vsx, dg-skip-if: { powerpc*-*-darwin* }.
- Backend-specific lowering depends on compiler support for `__builtin_cdtbcd`, `__builtin_cbcdtd`, `__builtin_addg6s`.

## Integration points
- The file integrates with GCC through `gcc.target/powerpc` target-specific expectations; any backend change that affects instruction names, ABI lowering, or builtin expansion can flip this test.
- Integration with the assembler output validator is explicit: `{ scan-assembler-times "cdtbcd " 1 }`, `{ scan-assembler-times "cbcdtd " 1 }`, `{ scan-assembler-times "addg6s " 1 }`, `{ scan-assembler-not "bl __builtin" }`.
- It also sits on the builtin front-end to backend boundary through `__builtin_cdtbcd`, `__builtin_cbcdtd`, `__builtin_addg6s`.

## Risks
- The main maintenance risk is brittleness: exact assembler regexes can fail after harmless instruction renaming, scheduling changes, or alternative-but-correct expansions.
- The test is configuration-sensitive; changing optimization level, CPU/SM selection, or target feature flags may legitimately change the generated form.
- Pure compile/assemble coverage does not prove runtime semantics, so a backend could still generate a wrong-but-pattern-matching sequence.

## Test/build signals
- Mode and flags: `dg-do` -> `compile { target { powerpc*-*-linux* } }`; options -> `-mdejagnu-cpu=power7 -O2`.
- Target gating: required effective targets `powerpc_vsx`; skip/xfail clauses `{ powerpc*-*-darwin* }`.
- End-of-test checks: `{ scan-assembler-times "cdtbcd " 1 }`, `{ scan-assembler-times "cbcdtd " 1 }`, `{ scan-assembler-times "addg6s " 1 }`, `{ scan-assembler-not "bl __builtin" }`.
- The dominant signal is static: success means the file compiles/assembles and the post-pass regex checks match the generated output.
