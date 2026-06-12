# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/lvsl-lvsr.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.

## Important APIs/data structures
- AltiVec/VSX APIs used directly: vec_lvsl, vec_lvsr.
- Important data representations: vector unsigned char.

## Control flow
- Primary entry points: foo.
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
- Direct includes: `altivec.h`
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do compile { target { powerpc64le-*-* } } } */
- Compilation behavior depends on explicit options: /* { dg-options "-O0 -Wno-deprecated" } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Its observable contract is not a library ABI but the generated compiler artifact: assembler mnemonics, dump annotations, or expected error text consumed by the testsuite harness.

## Risks
- Endianness-sensitive expectations can fail if the effective target or builtin semantics differ between big-endian and little-endian PowerPC configurations.
- Assembler or dump-pattern assertions are brittle against backend refactors, instruction aliases, or harmless scheduling/code-shape changes.

## Test/build signals
- Build mode and target scope: /* { dg-do compile { target { powerpc64le-*-* } } } */
- Key compiler flags: /* { dg-options "-O0 -Wno-deprecated" } */
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler-times "lvsl" 2 } } */; /* { dg-final { scan-assembler-times "lvsr" 2 } } */; /* { dg-final { scan-assembler-times {\mlxvd2x\M|\mp?lxv\M} 2 } } */; /* { dg-final { scan-assembler-times {\m(?:v|xx)permr?\M} 2 } } */
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
