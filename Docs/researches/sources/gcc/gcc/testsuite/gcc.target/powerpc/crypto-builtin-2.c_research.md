# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/crypto-builtin-2.c

## Purpose

`crypto-builtin-2.c` is a PowerPC testsuite case that captures one target feature, regression, or code-generation expectation for GCC.

## Important APIs/Data Structures

The key tested API surface is __builtin_crypto_vcipher, __builtin_crypto_vcipherlast, __builtin_crypto_vncipher, __builtin_crypto_vncipherlast, __builtin_crypto_vpermxor, __builtin_crypto_vpmsumb, __builtin_crypto_vpmsumd, __builtin_crypto_vpmsumh, __builtin_crypto_vpmsumw, __builtin_crypto_vsbox, and 2 more. Important local helpers/functions are use_builtins_d, use_builtins_w, use_builtins_h, use_builtins_b.

## Control Flow

There is effectively no runtime path. The file presents one minimal call site that should be rejected during front-end or target-option checking, and the DejaGnu expectation is anchored to the diagnostic attached to that line.

## Dependencies

Effective-target gates: dg-require-effective-target powerpc_vsx . Option dependencies: dg-options "-O2 -mdejagnu-cpu=power8 -mvsx -mno-crypto" .

## Integration Points

Integration is through GCC's PowerPC builtin tables and expander logic: the source uses the user-facing builtin or vector API, and the test asserts the backend lowers it to the intended ISA-specific instruction sequence or rejects it when the CPU/mode contract is not met.

## Risks

The risk surface is diagnostic churn. Backend option plumbing or builtin naming changes can alter the exact error path or wording and break the test even if the rejection remains semantically correct.

## Test/Build Signals

Hardware/ABI gating: dg-require-effective-target powerpc_vsx . Compilation options: dg-options "-O2 -mdejagnu-cpu=power8 -mvsx -mno-crypto" . Final pass/fail signals come from: p[0] = __builtin_crypto_vcipher (q[0], r[0]); /* { dg-error "'__builtin_crypto_vcipher' requires the '-mcrypto' option" } */, p[1] = __builtin_crypto_vcipherlast (q[1], r[1]); /* { dg-error "'__builtin_crypto_vcipherlast' requires the '-mcrypto' option" } */, p[2] = __builtin_crypto_vncipher (q[2], r[2]); /* { dg-error "'__builtin_crypto_vncipher' requires the '-mcrypto' option" } */, p[3] = __builtin_crypto_vncipherlast (q[3], r[3]); /* { dg-error "'__builtin_crypto_vncipherlast' requires the '-mcrypto' option" } */, and 3 more.
