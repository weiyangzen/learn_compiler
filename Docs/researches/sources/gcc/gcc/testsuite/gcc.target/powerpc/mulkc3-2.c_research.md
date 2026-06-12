# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/mulkc3-2.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.

## Important APIs/data structures
- Key callable units are the local test functions `multiply` that express the code pattern GCC is expected to optimize or diagnose.

## Control flow
- Primary entry points: multiply.
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do compile { target { powerpc*-*-* } } } */; /* { dg-require-effective-target powerpc_vsx } */; /* { dg-require-effective-target longdouble128 } */
- Compilation behavior depends on explicit options: /* { dg-options "-O2 -mvsx -mabi=ieeelongdouble -Wno-psabi" } */; /* { dg-additional-options "-mdejagnu-cpu=power8" { target { ! has_arch_pwr8 } } } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Its observable contract is not a library ABI but the generated compiler artifact: assembler mnemonics, dump annotations, or expected error text consumed by the testsuite harness.

## Risks
- The test is tightly coupled to ISA-level feature availability, so running it on a misconfigured CPU model or emulator can produce misleading failures.

## Test/build signals
- Build mode and target scope: /* { dg-do compile { target { powerpc*-*-* } } } */; /* { dg-require-effective-target powerpc_vsx } */; /* { dg-require-effective-target longdouble128 } */
- Key compiler flags: /* { dg-options "-O2 -mvsx -mabi=ieeelongdouble -Wno-psabi" } */; /* { dg-additional-options "-mdejagnu-cpu=power8" { target { ! has_arch_pwr8 } } } */
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler "bl __mulkc3" } } */
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
