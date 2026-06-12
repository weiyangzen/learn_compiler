# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/scalar_intrinsics.c

## Purpose
- AArch64 AdvSIMD/ACLE coverage for `scalar_intrinsics.c`; the source comment describes it as used to force a variable to a SIMD register.. It centers on top-level functions `test_vaddd_u64`, `test_vaddd_s64`, `test_vaddd_s64_2`, `test_vceqd_s64`, and others; key operations through `vaddd_u64`, `vaddd_s64`, `vceqd_s64`, `vceqzd_s64`, `vcged_s64`, and related calls; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `test_vaddd_u64`, `test_vaddd_s64`, `test_vaddd_s64_2`, `test_vceqd_s64`, `test_vceqzd_s64`, `test_vcged_s64`, `test_vcled_s64`, `test_vcgezd_s64`, `test_vcged_u64`, `test_vcgtd_s64`, and additional helpers
- Referenced external or forward-declared functions: `vaddd_u64`, `vaddd_s64`, `force_simd`, `vpaddd_f64`, `vpaddd_s64`, `vpaddd_u64`, `vqaddd_u64`, `vqadds_u32`, `vqaddh_u16`, `vqaddb_u8`, and others
- Important data types: `int8x16_t`, `uint8x16_t`, `int16x8_t`, `uint16x8_t`, `int32x4_t`, `uint32x4_t`, `int64x2_t`, `uint64x2_t`, `float64x2_t`, `uint64x1_t`, `int16x4_t`, `int32x2_t`
- Compiler builtins or ACLE intrinsics under test: `vaddd_u64`, `vaddd_s64`, `vceqd_s64`, `vceqzd_s64`, `vcged_s64`, `vcled_s64`, `vcgezd_s64`, `vcged_u64`, `vcgtd_s64`, `vcltd_s64`, `vcgtzd_s64`, `vcgtd_u64`
- Macro-level contract: `#define force_simd(V1) asm volatile ("mov %d0, %1.d[0]" \`

## Control Flow
- Function bodies are straight-line wrappers or small expressions; they exist to trigger specific AArch64 lowering paths and let the harness inspect the generated output.
- The functions are intentionally independent, so each one isolates a separate pattern, operand shape, or ABI transition for the backend to lower.

## Dependencies
- Direct includes: `arm_neon.h`
- Harness-supplied build flags: `{ dg-options "-O2 -dp" }`
- Referenced call targets or helper APIs: `vaddd_u64`, `vaddd_s64`, `force_simd`, `vceqd_s64`, `vceqzd_s64`, `vcged_s64`, `vcled_s64`, `vcgezd_s64`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Tied to the AArch64 ACLE front end and AdvSIMD builtin mapping, because the source exercises NEON/SHA intrinsics via `arm_neon.h`.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.
- ACLE intrinsic wrappers rely on stable builtin naming and type lowering, so header or builtin signature churn can invalidate the source or shift which instruction sequence is accepted.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-options "-O2 -dp" }`; `{ dg-final { scan-assembler-times "\\tadd\\tx\[0-9\]+" 2 } }`; `{ dg-final { scan-assembler-times "\\tadd\\td\[0-9\]+" 1 } }`; `{ dg-final { scan-assembler-times "\\tcmeq\\td\[0-9\]+, d\[0-9\]+, d\[0-9\]+" 1 } }`; `{ dg-final { scan-assembler-times "\\tcmeq\\td\[0-9\]+, d\[0-9\]+, #?0" 1 } }`; `{ dg-final { scan-assembler-times "\\tcmge\\td\[0-9\]+, d\[0-9\]+, d\[0-9\]+" 2 } }`; `{ dg-final { scan-assembler-times "\\tcmhs\\td\[0-9\]+, d\[0-9\]+, d\[0-9\]+" 1 } }`; `{ dg-final { scan-assembler-times "\\tcmgt\\td\[0-9\]+, d\[0-9\]+, d\[0-9\]+" 2 } }`; `{ dg-final { scan-assembler-times "\\tcmgt\\td\[0-9\]+, d\[0-9\]+, #?0" 1 } }`; additional directives omitted
- Post-build validation relies on: `{ dg-final { scan-assembler-times "\\tadd\\tx\[0-9\]+" 2 } }`; `{ dg-final { scan-assembler-times "\\tadd\\td\[0-9\]+" 1 } }`; `{ dg-final { scan-assembler-times "\\tcmeq\\td\[0-9\]+, d\[0-9\]+, d\[0-9\]+" 1 } }`; `{ dg-final { scan-assembler-times "\\tcmeq\\td\[0-9\]+, d\[0-9\]+, #?0" 1 } }`; `{ dg-final { scan-assembler-times "\\tcmge\\td\[0-9\]+, d\[0-9\]+, d\[0-9\]+" 2 } }`; `{ dg-final { scan-assembler-times "\\tcmhs\\td\[0-9\]+, d\[0-9\]+, d\[0-9\]+" 1 } }`; `{ dg-final { scan-assembler-times "\\tcmgt\\td\[0-9\]+, d\[0-9\]+, d\[0-9\]+" 2 } }`; `{ dg-final { scan-assembler-times "\\tcmgt\\td\[0-9\]+, d\[0-9\]+, #?0" 1 } }`; additional scan rules omitted
- The source contains 155 explicit `return` statements, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
