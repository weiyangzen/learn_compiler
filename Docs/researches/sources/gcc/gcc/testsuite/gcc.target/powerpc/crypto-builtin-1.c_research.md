# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/crypto-builtin-1.c

## Purpose

`crypto-builtin-1.c` is a PowerPC testsuite case that captures one target feature, regression, or code-generation expectation for GCC.

## Important APIs/Data Structures

The key tested API surface is __builtin_crypto_vcipher, __builtin_crypto_vcipherlast, __builtin_crypto_vncipher, __builtin_crypto_vncipherlast, __builtin_crypto_vpermxor, __builtin_crypto_vpmsum, __builtin_crypto_vpmsumb, __builtin_crypto_vpmsumd, __builtin_crypto_vpmsumh, __builtin_crypto_vpmsumw, and 9 more. Notable local data structures or type aliases include vector. Important local helpers/functions are crypto1, crypto1_be, crypto2, crypto2_be, crypto3, crypto3_be, crypto4, crypto4_be, crypto5, crypto5_be, and 16 more.

## Control Flow

Control flow is intentionally minimal. The test exposes a small function or declaration pattern that drives one optimizer/backend decision, and the final DejaGnu checks validate the resulting dump or assembly.

## Dependencies

Included headers: altivec.h. Effective-target gates: dg-require-effective-target powerpc_vsx . Option dependencies: dg-options "-mdejagnu-cpu=power8 -mvsx -O2 -ftree-vectorize -fvect-cost-model=dynamic -fno-unroll-loops -fno-unroll-all-loops" .

## Integration Points

Integration is through GCC's PowerPC builtin tables and expander logic: the source uses the user-facing builtin or vector API, and the test asserts the backend lowers it to the intended ISA-specific instruction sequence or rejects it when the CPU/mode contract is not met.

## Risks

The biggest risk is pattern fragility. Many assertions are tied to exact instruction mnemonics or dump substrings, so harmless backend reshaping can fail the test if GCC still produces correct code through a different but equivalent sequence.

## Test/Build Signals

Hardware/ABI gating: dg-require-effective-target powerpc_vsx . Compilation options: dg-options "-mdejagnu-cpu=power8 -mvsx -O2 -ftree-vectorize -fvect-cost-model=dynamic -fno-unroll-loops -fno-unroll-all-loops" . Final pass/fail signals come from: /* { dg-final { scan-assembler-times "vcipher "      2 } } */, /* { dg-final { scan-assembler-times "vcipherlast "  2 } } */, /* { dg-final { scan-assembler-times "vncipher "     2 } } */, /* { dg-final { scan-assembler-times "vncipherlast " 2 } } */, and 8 more.
