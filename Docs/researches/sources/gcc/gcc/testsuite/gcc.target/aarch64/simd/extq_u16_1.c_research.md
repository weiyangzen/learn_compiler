# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/extq_u16_1.c

## Purpose
- AArch64 AdvSIMD/ACLE coverage for `extq_u16_1.c`; the source comment describes it as test the `vextQu16' AArch64 SIMD intrinsic.. It centers on backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- The source acts mainly as a harness shell around included helpers: `arm_neon.h`, `extq_u16.x`

## Control Flow
- The visible source file contains almost no executable logic of its own; operational flow is delegated to included helper fragments or the test harness.

## Dependencies
- Direct includes: `arm_neon.h`, `extq_u16.x`
- Harness-supplied build flags: `{ dg-options "-save-temps -O3 -fno-inline" }`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Tied to the AArch64 ACLE front end and AdvSIMD builtin mapping, because the source exercises NEON/SHA intrinsics via `arm_neon.h`.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.
- ACLE intrinsic wrappers rely on stable builtin naming and type lowering, so header or builtin signature churn can invalidate the source or shift which instruction sequence is accepted.

## Test/Build Signals
- DejaGnu directives: `{ dg-do run }`; `{ dg-options "-save-temps -O3 -fno-inline" }`; `{ dg-final { scan-assembler-times "ext\[ \t\]+\[vV\]\[0-9\]+\.16\[bB\], ?\[vV\]\[0-9\]+\.16\[bB\], ?\[vV\]\[0-9\]+\.16\[bB\], ?#\[0-9\]+\(?:.2\)?\(?:\[ \t\]+@\[a-zA-Z0-9 \]+\)?\n" 7 } }`
- Post-build validation relies on: `{ dg-final { scan-assembler-times "ext\[ \t\]+\[vV\]\[0-9\]+\.16\[bB\], ?\[vV\]\[0-9\]+\.16\[bB\], ?\[vV\]\[0-9\]+\.16\[bB\], ?#\[0-9\]+\(?:.2\)?\(?:\[ \t\]+@\[a-zA-Z0-9 \]+\)?\n" 7 } }`
