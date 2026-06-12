# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/clone3.c

## Purpose

`clone3.c` exists to validate a PowerPC target-specific behavior. The file's own comments describe it as: Power9 (aka, ISA 3.0) has a MODSD instruction to do modulus, while Power8 (aka, ISA 2.07) has to do modulus with divide and multiply. Make sure both clone functions are generated. FUTURE has pc-relative instructions t...

## Important APIs/Data Structures

Important local helpers/functions are __attribute__, mod_func_or.

## Control Flow

Control flow is intentionally minimal. The test exposes a small function or declaration pattern that drives one optimizer/backend decision, and the final DejaGnu checks validate the resulting dump or assembly.

## Dependencies

Effective-target gates: dg-require-effective-target powerpc_pcrel , dg-require-effective-target ppc_cpu_supports_hw . Option dependencies: dg-options "-mdejagnu-cpu=power8 -O2" .

## Integration Points

This file integrates with GCC's function multi-versioning support. `target_clones` drives clone emission and, on supported Linux targets, IFUNC-style dispatch or separate symbol bodies that are then inspected in the generated assembly or exercised at runtime.

## Risks

The biggest risk is pattern fragility. Many assertions are tied to exact instruction mnemonics or dump substrings, so harmless backend reshaping can fail the test if GCC still produces correct code through a different but equivalent sequence.

## Test/Build Signals

Hardware/ABI gating: dg-require-effective-target powerpc_pcrel , dg-require-effective-target ppc_cpu_supports_hw . Compilation options: dg-options "-mdejagnu-cpu=power8 -O2" . Final pass/fail signals come from: /* { dg-final { scan-assembler-times {\mdivd\M}  1 { xfail *-*-* } } } */, /* { dg-final { scan-assembler-times {\mmulld\M} 1 { xfail *-*-* } } } */, /* { dg-final { scan-assembler-times {\mmodsd\M} 2 { xfail *-*-* } } } */, /* { dg-final { scan-assembler-times {\mpld\M}   1 } } */.
