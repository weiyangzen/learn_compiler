# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/int_comparisons_1.c

## Purpose
- AArch64 AdvSIMD/ACLE coverage for `int_comparisons_1.c`; the source comment describes it as scan-assembler test, so, incorporate as little other code as possible.. It centers on backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- The source acts mainly as a harness shell around included helpers: `arm_neon.h`, `int_comparisons.x`

## Control Flow
- The visible source file contains almost no executable logic of its own; operational flow is delegated to included helper fragments or the test harness.

## Dependencies
- Direct includes: `arm_neon.h`, `int_comparisons.x`
- Harness-supplied build flags: `{ dg-options "-O3 -fno-inline" }`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Tied to the AArch64 ACLE front end and AdvSIMD builtin mapping, because the source exercises NEON/SHA intrinsics via `arm_neon.h`.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.
- ACLE intrinsic wrappers rely on stable builtin naming and type lowering, so header or builtin signature churn can invalidate the source or shift which instruction sequence is accepted.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-options "-O3 -fno-inline" }`; `{ dg-final { scan-assembler-times "\[ \t\]cmeq\[ \t\]+v\[0-9\]+\.\[0-9\]+\[bshd\],\[ \t\] v\[0-9\]+\.\[0-9\]+\[bshd\],\[ \t\] #?0" 14 } }`; `{ dg-final { scan-assembler-times "\[ \t\]cmeq\[ \t\]+d\[0-9\]+,\[ \t\] d\[0-9\]+,\[ \t\] #?0" 4 } }`; `{ dg-final { scan-assembler-times "\[ \t\]cmeq\[ \t\]+v\[0-9\]+\.\[0-9\]+\[bshd\],\[ \t\] v\[0-9\]+\.\[0-9\]+\[bshd\],\[ \t\]+v\[0-9\]+\.\[0-9\]+\[bshd\]" 14 } }`; `{ dg-final { scan-assembler-times "\[ \t\]cmeq\[ \t\]+d\[0-9\]+,\[ \t\] d\[0-9\]+,\[ \t\]+d\[0-9\]+" 4 } }`; `{ dg-final { scan-assembler-times "\[ \t\]cmtst\[ \t\]+v\[0-9\]+\.\[0-9\]+\[bshd\],\[ \t\] v\[0-9\]+\.\[0-9\]+\[bshd\],\[ \t\]+v\[0-9\]+\.\[0-9\]+\[bshd\]" 14 } }`; `{ dg-final { scan-assembler-times "\[ \t\]cmtst\[ \t\]+d\[0-9\]+,\[ \t\] d\[0-9\]+,\[ \t\]+d\[0-9\]+" 4 } }`; `{ dg-final { scan-assembler-times "\[ \t\]cmge\[ \t\]+v\[0-9\]+\.\[0-9\]+\[bshd\],\[ \t\] v\[0-9\]+\.\[0-9\]+\[bshd\],\[ \t\]+v\[0-9\]+\.\[0-9\]+\[bshd\]" 14 } }`; `{ dg-final { scan-assembler-times "\[ \t\]cmge\[ \t\]+d\[0-9\]+,\[ \t\] d\[0-9\]+,\[ \t\]+d\[0-9\]+" 4 } }`; additional directives omitted
- Post-build validation relies on: `{ dg-final { scan-assembler-times "\[ \t\]cmeq\[ \t\]+v\[0-9\]+\.\[0-9\]+\[bshd\],\[ \t\] v\[0-9\]+\.\[0-9\]+\[bshd\],\[ \t\] #?0" 14 } }`; `{ dg-final { scan-assembler-times "\[ \t\]cmeq\[ \t\]+d\[0-9\]+,\[ \t\] d\[0-9\]+,\[ \t\] #?0" 4 } }`; `{ dg-final { scan-assembler-times "\[ \t\]cmeq\[ \t\]+v\[0-9\]+\.\[0-9\]+\[bshd\],\[ \t\] v\[0-9\]+\.\[0-9\]+\[bshd\],\[ \t\]+v\[0-9\]+\.\[0-9\]+\[bshd\]" 14 } }`; `{ dg-final { scan-assembler-times "\[ \t\]cmeq\[ \t\]+d\[0-9\]+,\[ \t\] d\[0-9\]+,\[ \t\]+d\[0-9\]+" 4 } }`; `{ dg-final { scan-assembler-times "\[ \t\]cmtst\[ \t\]+v\[0-9\]+\.\[0-9\]+\[bshd\],\[ \t\] v\[0-9\]+\.\[0-9\]+\[bshd\],\[ \t\]+v\[0-9\]+\.\[0-9\]+\[bshd\]" 14 } }`; `{ dg-final { scan-assembler-times "\[ \t\]cmtst\[ \t\]+d\[0-9\]+,\[ \t\] d\[0-9\]+,\[ \t\]+d\[0-9\]+" 4 } }`; `{ dg-final { scan-assembler-times "\[ \t\]cmge\[ \t\]+v\[0-9\]+\.\[0-9\]+\[bshd\],\[ \t\] v\[0-9\]+\.\[0-9\]+\[bshd\],\[ \t\]+v\[0-9\]+\.\[0-9\]+\[bshd\]" 14 } }`; `{ dg-final { scan-assembler-times "\[ \t\]cmge\[ \t\]+d\[0-9\]+,\[ \t\] d\[0-9\]+,\[ \t\]+d\[0-9\]+" 4 } }`; additional scan rules omitted
