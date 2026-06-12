# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/addlv_zext.c

## Purpose
- AArch64 AdvSIMD/ACLE coverage for `addlv_zext.c`; the source comment describes it as foo_8_32: uaddlv h0, v0.8b str s0, \[x0\] ret. It centers on top-level functions `foo_8_32`, `foo_8_64`, `foo_16_64`, `fooq_8_32`, and others; key operations through `vaddlv_u8`, `vaddlv_u16`, `vaddlvq_u8`, `vaddlvq_u16`; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `foo_8_32`, `foo_8_64`, `foo_16_64`, `fooq_8_32`, `fooq_8_64`, `fooq_16_64`
- Important data types: `uint8x8_t`, `uint16x4_t`, `uint8x16_t`, `uint16x8_t`
- Compiler builtins or ACLE intrinsics under test: `vaddlv_u8`, `vaddlv_u16`, `vaddlvq_u8`, `vaddlvq_u16`

## Control Flow
- Function bodies are straight-line wrappers or small expressions; they exist to trigger specific AArch64 lowering paths and let the harness inspect the generated output.
- The functions are intentionally independent, so each one isolates a separate pattern, operand shape, or ABI transition for the backend to lower.

## Dependencies
- Direct includes: `arm_neon.h`
- Harness-supplied build flags: `{ dg-additional-options "--save-temps -O1" }`
- Referenced call targets or helper APIs: `vaddlv_u8`, `vaddlv_u16`, `vaddlvq_u8`, `vaddlvq_u16`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Tied to the AArch64 ACLE front end and AdvSIMD builtin mapping, because the source exercises NEON/SHA intrinsics via `arm_neon.h`.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.
- ACLE intrinsic wrappers rely on stable builtin naming and type lowering, so header or builtin signature churn can invalidate the source or shift which instruction sequence is accepted.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-additional-options "--save-temps -O1" }`; `{ dg-final { check-function-bodies " " "" "" } }`
- Post-build validation relies on: `{ dg-final { check-function-bodies " " "" "" } }`
