# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/p8vector-int128-1.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.

## Important APIs/data structures
- Builtin interfaces under test: __builtin_vec_add, __builtin_vec_vaddcuq, __builtin_vec_vaddecuq, __builtin_vec_vaddeuqm, __builtin_vec_vsubcuq, __builtin_vec_vsubecuq, __builtin_vec_vsubeuqm, __builtin_vec_vsubuqm.
- Preprocessor scaffolding: TYPE.

## Control flow
- Primary entry points: do_addcuq, do_adduqm, do_addeuqm, do_addecuq, do_subeuqm, do_subecuq, do_subcuq, do_subuqm, do_zero, do_minus_one.
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
- Direct includes: `altivec.h`
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do compile } */; /* { dg-skip-if "" { powerpc*-*-darwin* } } */; /* { dg-require-effective-target powerpc_vsx } */; /* { dg-require-effective-target int128 } */
- Compilation behavior depends on explicit options: /* { dg-options "-mdejagnu-cpu=power8 -mvsx -O3" } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Its observable contract is not a library ABI but the generated compiler artifact: assembler mnemonics, dump annotations, or expected error text consumed by the testsuite harness.

## Risks
- Assembler or dump-pattern assertions are brittle against backend refactors, instruction aliases, or harmless scheduling/code-shape changes.
- The test is tightly coupled to ISA-level feature availability, so running it on a misconfigured CPU model or emulator can produce misleading failures.

## Test/build signals
- Build mode and target scope: /* { dg-do compile } */; /* { dg-skip-if "" { powerpc*-*-darwin* } } */; /* { dg-require-effective-target powerpc_vsx } */; /* { dg-require-effective-target int128 } */
- Key compiler flags: /* { dg-options "-mdejagnu-cpu=power8 -mvsx -O3" } */
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler	   "vaddcuq"   } } */; /* { dg-final { scan-assembler	   "vadduqm"   } } */; /* { dg-final { scan-assembler	   "vaddecuq"  } } */; /* { dg-final { scan-assembler	   "vaddeuqm"  } } */; /* { dg-final { scan-assembler	   "vsubecuq"  } } */; ...
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
