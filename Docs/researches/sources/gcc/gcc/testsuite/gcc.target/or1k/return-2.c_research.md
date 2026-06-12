# Research: sources/gcc/gcc/testsuite/gcc.target/or1k/return-2.c

## Purpose
- This file is a GCC target testsuite case for the OpenRISC 1000 backend, ABI, and instruction selection. It runs in `compile` mode and concentrates on return-value ABI placement and epilogue generation.
- The active test flags are `-O2`, so the behavior being checked is tied to a specific optimization/ISA configuration.
- The leading source comment frames the intent as: Large structs are returned at a memory address passed in r3..
- The concrete surface under test is the code in `getstruct`.

## Important APIs/data structures
- Functions defined in the file: `getstruct`.
- Declared types and vector forms: `struct a`.
- Macros and compile-time constants: none.
- Builtins, intrinsics, or special runtime hooks: none.
- Included headers or source fragments: none; file-scope globals/constants: none.

## Control flow
- The operational flow is spread across 1 function(s): `getstruct`.
- The generated program shape is almost entirely straight-line, which makes the assembly scans easier to attribute to a single idiom.

## Dependencies
- Direct source dependencies: headers/fragments none and external symbols none.
- Test-harness dependencies from DejaGnu directives: none beyond the default target harness.
- The dependency surface is mostly the target backend itself rather than a large library stack.

## Integration points
- The file integrates with GCC through `gcc.target/or1k` target-specific expectations; any backend change that affects instruction names, ABI lowering, or builtin expansion can flip this test.
- Integration with the assembler output validator is explicit: `{ scan-assembler-not "r12," }`, `{ scan-assembler "l.or\\s+r11, r3, r3" }`, `{ scan-assembler-times "l.sw\\s+\\d+.r3.," 3 }`.

## Risks
- The main maintenance risk is brittleness: exact assembler regexes can fail after harmless instruction renaming, scheduling changes, or alternative-but-correct expansions.
- The test is configuration-sensitive; changing optimization level, CPU/SM selection, or target feature flags may legitimately change the generated form.
- Pure compile/assemble coverage does not prove runtime semantics, so a backend could still generate a wrong-but-pattern-matching sequence.

## Test/build signals
- Mode and flags: `dg-do` -> `compile`; options -> `-O2`.
- Target gating: required effective targets none; skip/xfail clauses none.
- End-of-test checks: `{ scan-assembler-not "r12," }`, `{ scan-assembler "l.or\\s+r11, r3, r3" }`, `{ scan-assembler-times "l.sw\\s+\\d+.r3.," 3 }`.
- The dominant signal is static: success means the file compiles/assembles and the post-pass regex checks match the generated output.
