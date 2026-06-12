# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/p9-xxbr-3.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.

## Important APIs/data structures
- Builtin interfaces under test: __builtin_bswap16, __builtin_bswap32, __builtin_bswap64.

## Control flow
- Primary entry points: do_bswap16_mem, do_bswap16_reg, do_bswap16_store, do_bswap16_vect, do_bswap32_mem, do_bswap32_reg, do_bswap32_store, do_bswap32_vect, do_bswap64_mem, do_bswap64_reg....
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do compile { target lp64 } } */; /* { dg-require-effective-target powerpc_vsx } */
- Compilation behavior depends on explicit options: /* { dg-options "-mdejagnu-cpu=power9 -mvsx -O2" } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Its observable contract is not a library ABI but the generated compiler artifact: assembler mnemonics, dump annotations, or expected error text consumed by the testsuite harness.

## Risks
- Assembler or dump-pattern assertions are brittle against backend refactors, instruction aliases, or harmless scheduling/code-shape changes.
- The test is tightly coupled to ISA-level feature availability, so running it on a misconfigured CPU model or emulator can produce misleading failures.

## Test/build signals
- Build mode and target scope: /* { dg-do compile { target lp64 } } */; /* { dg-require-effective-target powerpc_vsx } */
- Key compiler flags: /* { dg-options "-mdejagnu-cpu=power9 -mvsx -O2" } */
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler-times "xxbrd"  3  } } */; /* { dg-final { scan-assembler-times "xxbrh"  1  } } */; /* { dg-final { scan-assembler-times "xxbrw"  1  } } */; /* { dg-final { scan-assembler-times "ldbrx"  1  } } */; /* { dg-final { scan-assembler-times "lhbrx"  1  } } */; ...
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
