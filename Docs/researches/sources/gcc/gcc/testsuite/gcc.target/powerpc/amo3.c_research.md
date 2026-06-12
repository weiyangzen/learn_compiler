# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/amo3.c

## Purpose
- This file is a GCC target testsuite case for the PowerPC backend, including ISA-specific builtins and code generation. It runs in `compile { target { lp64 } }` mode and concentrates on atomic builtin lowering and memory-order code generation.
- The active test flags are `-mdejagnu-cpu=power9 -O2`, so the behavior being checked is tied to a specific optimization/ISA configuration.
- The leading source comment frames the intent as: Verify whether the compiler generates expected code for the ISA 3.0 amo (atomic memory operations) functions.
- The concrete surface under test is the code in `do_lw_cs_ne`, `do_lw_scs_ne`, `do_lw_inc_equal`, `do_lw_sinc_equal`, `do_lw_inc_bounded`, `do_lw_sinc_bounded`, and 14 more.

## Important APIs/data structures
- Functions defined in the file: `do_lw_cs_ne`, `do_lw_scs_ne`, `do_lw_inc_equal`, `do_lw_sinc_equal`, `do_lw_inc_bounded`, `do_lw_sinc_bounded`, `do_lw_dec_bounded`, `do_lw_sdec_bounded`, and 12 more.
- Declared types and vector forms: none.
- Macros and compile-time constants: none.
- Builtins, intrinsics, or special runtime hooks: none.
- Included headers or source fragments: `<amo.h>`, `<stdint.h>`; file-scope globals/constants: none.

## Control flow
- The operational flow is spread across 20 function(s): `do_lw_cs_ne`, `do_lw_scs_ne`, `do_lw_inc_equal`, `do_lw_sinc_equal`, `do_lw_inc_bounded`, `do_lw_sinc_bounded`, `do_lw_dec_bounded`, `do_lw_sdec_bounded`, and 12 more.
- The generated program shape is almost entirely straight-line, which makes the assembly scans easier to attribute to a single idiom.

## Dependencies
- Direct source dependencies: headers/fragments `<amo.h>`, `<stdint.h>` and external symbols none.
- Test-harness dependencies from DejaGnu directives: none beyond the default target harness.
- The dependency surface is mostly the target backend itself rather than a large library stack.

## Integration points
- The file integrates with GCC through `gcc.target/powerpc` target-specific expectations; any backend change that affects instruction names, ABI lowering, or builtin expansion can flip this test.
- Integration with the assembler output validator is explicit: `{ scan-assembler-times {\mldat\M} 8 }`, `{ scan-assembler-times {\mlwat\M} 8 }`, `{ scan-assembler-times {\mstdat\M} 2 }`, `{ scan-assembler-times {\mstwat\M} 2 }`.

## Risks
- The main maintenance risk is brittleness: exact assembler regexes can fail after harmless instruction renaming, scheduling changes, or alternative-but-correct expansions.
- The test is configuration-sensitive; changing optimization level, CPU/SM selection, or target feature flags may legitimately change the generated form.
- Pure compile/assemble coverage does not prove runtime semantics, so a backend could still generate a wrong-but-pattern-matching sequence.

## Test/build signals
- Mode and flags: `dg-do` -> `compile { target { lp64 } }`; options -> `-mdejagnu-cpu=power9 -O2`.
- Target gating: required effective targets none; skip/xfail clauses none.
- End-of-test checks: `{ scan-assembler-times {\mldat\M} 8 }`, `{ scan-assembler-times {\mlwat\M} 8 }`, `{ scan-assembler-times {\mstdat\M} 2 }`, `{ scan-assembler-times {\mstwat\M} 2 }`.
- The dominant signal is static: success means the file compiles/assembles and the post-pass regex checks match the generated output.
