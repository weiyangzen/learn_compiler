# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/p10-arch31.c

## Purpose
- Runnable target test that validates PowerPC-specific code generation or builtin behavior by executing compiled code on matching hardware or an equivalent effective target.

## Important APIs/data structures
- Builtin interfaces under test: __builtin_cpu_supports.

## Control flow
- Primary entry points: main.

## Dependencies
- Direct includes: `stdio.h`, `stdlib.h`
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do run { target { power10_hw } } } */; /* { dg-do link { target { ! power10_hw } } } */; /* { dg-require-effective-target power10_ok } */
- Compilation behavior depends on explicit options: /* { dg-options "-mdejagnu-cpu=power10 -O2" } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.

## Risks
- The test is tightly coupled to ISA-level feature availability, so running it on a misconfigured CPU model or emulator can produce misleading failures.

## Test/build signals
- Build mode and target scope: /* { dg-do run { target { power10_hw } } } */; /* { dg-do link { target { ! power10_hw } } } */; /* { dg-require-effective-target power10_ok } */
- Key compiler flags: /* { dg-options "-mdejagnu-cpu=power10 -O2" } */
- A passing run requires the executable to complete without calling `abort`/`__builtin_abort`; some files print more detail only when DEBUG is enabled.
