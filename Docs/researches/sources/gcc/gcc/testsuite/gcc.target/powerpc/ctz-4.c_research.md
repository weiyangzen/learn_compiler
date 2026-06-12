# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/ctz-4.c

## Purpose

`ctz-4.c` is a PowerPC testsuite case that captures one target feature, regression, or code-generation expectation for GCC.

## Important APIs/Data Structures

The key tested API surface is vec_vctz, vec_vctzb, vec_vctzd, vec_vctzh, vec_vctzw. Important local helpers/functions are count_trailing_zeros_v16qi_1s, count_trailing_zeros_v16qi_2s, count_trailing_zeros_v16qi_1u, count_trailing_zeros_v16qi_2u, count_trailing_zeros_v8hi_1s, count_trailing_zeros_v8hi_2s, count_trailing_zeros_v8hi_1u, count_trailing_zeros_v8hi_2u, count_trailing_zeros_v4si_1s, count_trailing_zeros_v4si_2s, and 6 more.

## Control Flow

Control flow is intentionally minimal. The test exposes a small function or declaration pattern that drives one optimizer/backend decision, and the final DejaGnu checks validate the resulting dump or assembly.

## Dependencies

Included headers: altivec.h. Effective-target gates: dg-require-effective-target powerpc_vsx . Option dependencies: dg-options "-mdejagnu-cpu=power9 -mvsx -O2" .

## Integration Points

Integration is through GCC's PowerPC builtin tables and expander logic: the source uses the user-facing builtin or vector API, and the test asserts the backend lowers it to the intended ISA-specific instruction sequence or rejects it when the CPU/mode contract is not met.

## Risks

The biggest risk is pattern fragility. Many assertions are tied to exact instruction mnemonics or dump substrings, so harmless backend reshaping can fail the test if GCC still produces correct code through a different but equivalent sequence.

## Test/Build Signals

Hardware/ABI gating: dg-require-effective-target powerpc_vsx . Compilation options: dg-options "-mdejagnu-cpu=power9 -mvsx -O2" . Final pass/fail signals come from: /* { dg-final { scan-assembler "vctzb" } } */, /* { dg-final { scan-assembler "vctzd" } } */, /* { dg-final { scan-assembler "vctzh" } } */, /* { dg-final { scan-assembler "vctzw" } } */, and 2 more.
