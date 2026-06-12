# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/p8vector-fp.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.

## Important APIs/data structures
- Builtin interfaces under test: __builtin_fabs, __builtin_fabsf, __builtin_sqrt, __builtin_sqrtf.

## Control flow
- Primary entry points: abs_sf, nabs_sf, neg_sf, add_sf, sub_sf, mul_sf, div_sf, sqrt_sf, abs_df, nabs_df....
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do compile { target { powerpc*-*-* } } } */; /* { dg-skip-if "" { powerpc*-*-darwin* } } */; /* { dg-require-effective-target powerpc_vsx } */
- Compilation behavior depends on explicit options: /* { dg-options "-mdejagnu-cpu=power8 -mvsx -O2 -fno-math-errno" } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Its observable contract is not a library ABI but the generated compiler artifact: assembler mnemonics, dump annotations, or expected error text consumed by the testsuite harness.

## Risks
- The test is tightly coupled to ISA-level feature availability, so running it on a misconfigured CPU model or emulator can produce misleading failures.

## Test/build signals
- Build mode and target scope: /* { dg-do compile { target { powerpc*-*-* } } } */; /* { dg-skip-if "" { powerpc*-*-darwin* } } */; /* { dg-require-effective-target powerpc_vsx } */
- Key compiler flags: /* { dg-options "-mdejagnu-cpu=power8 -mvsx -O2 -fno-math-errno" } */
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler "xsabsdp"  } } */; /* { dg-final { scan-assembler "xsadddp"  } } */; /* { dg-final { scan-assembler "xsaddsp"  } } */; /* { dg-final { scan-assembler "xsdivdp"  } } */; /* { dg-final { scan-assembler "xsdivsp"  } } */; ...
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
