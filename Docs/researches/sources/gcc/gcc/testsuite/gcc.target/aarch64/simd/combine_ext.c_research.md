# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/combine_ext.c

## Purpose
- AArch64 AdvSIMD/ACLE coverage for `combine_ext.c`. It centers on backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Important data types: `int8x16_t`, `int16x8_t`, `int32x4_t`, `int64x2_t`, `uint8x16_t`, `uint16x8_t`, `uint32x4_t`, `uint64x2_t`, `float16x8_t`, `float32x4_t`
- Macro-level contract: `#define TEST_COMBINE_HIGH_LOW_1(TYPE, SUFF) \`; `#define TEST_COMBINE_HIGH_LOW_2(TYPE, SUFF) \`
- The source acts mainly as a harness shell around included helpers: `arm_neon.h`

## Control Flow
- The visible source file contains almost no executable logic of its own; operational flow is delegated to included helper fragments or the test harness.

## Dependencies
- Direct includes: `arm_neon.h`
- Harness-supplied build flags: `{ dg-options "-O1 -fdump-tree-optimized" }`
- Referenced call targets or helper APIs: `_1`, `SUFF`, `_2`, `TEST_COMBINE_HIGH_LOW_1`, `TEST_COMBINE_HIGH_LOW_2`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Tied to the AArch64 ACLE front end and AdvSIMD builtin mapping, because the source exercises NEON/SHA intrinsics via `arm_neon.h`.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.
- ACLE intrinsic wrappers rely on stable builtin naming and type lowering, so header or builtin signature churn can invalidate the source or shift which instruction sequence is accepted.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-options "-O1 -fdump-tree-optimized" }`; `{ dg-final { scan-tree-dump-times "VEC_PERM_EXPR" 20 "optimized" } }`; `{ dg-final { scan-assembler-times {ext\tv0.16b, v0.16b, v0.16b, #8} 10 } }`; `{ dg-final { scan-assembler-times {ext\tv0.16b, v0.16b, v1.16b, #8} 10 } }`
- Post-build validation relies on: `{ dg-final { scan-tree-dump-times "VEC_PERM_EXPR" 20 "optimized" } }`; `{ dg-final { scan-assembler-times {ext\tv0.16b, v0.16b, v0.16b, #8} 10 } }`; `{ dg-final { scan-assembler-times {ext\tv0.16b, v0.16b, v1.16b, #8} 10 } }`
- The source contains 2 explicit `return` statements, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
