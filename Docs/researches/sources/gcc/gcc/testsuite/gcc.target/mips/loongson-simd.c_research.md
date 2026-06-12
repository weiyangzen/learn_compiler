# Research: sources/gcc/gcc/testsuite/gcc.target/mips/loongson-simd.c

## Purpose
Acts as a runtime regression test for the MIPS backend, checking Loongson-specific instruction selection or intrinsics.

## Important APIs/Data Structures
Macros: `UINT16x4_MAX`, `UINT8x8_MAX`, `INT8x8_MAX`, `INT16x4_MAX`, `INT32x2_MAX`. Type aliases/data wrappers: `v`. Defined functions: `test_packsswh`, `test_packsshb`, `test_packushb`, `test_paddw_u`, `test_paddw_s`, `test_paddh_u`, `test_paddh_s`, `test_paddb_u`, `test_paddb_s`, `test_paddd_u`, `test_paddd_s`, `test_paddsh`. Key file-scope objects or value carriers: `int32x2_encap_t`, `int16x4_encap_t`, `int8x8_encap_t`, `uint32x2_encap_t`, `uint16x4_encap_t`, `uint8x8_encap_t`, `t`, `r`, `INT16x4_MAX`, `INT8x8_MAX`, `UINT8x8_MAX`, `a`. System/library headers: `loongson-mmiintrin.h`, `stdio.h`, `stdint.h`, `assert.h`, `limits.h`.

## Control Flow
Runtime validation is fail-fast: results are checked immediately with `abort` or `assert`, so any semantic mismatch stops the test at once. The file defines a family of closely related helpers so the same backend feature is exercised across many signature or operand variants.

## Dependencies
System/library dependencies: `loongson-mmiintrin.h`, `stdio.h`, `stdint.h`, `assert.h`, `limits.h`. Harness dependencies: effective-target predicates, the exact `dg-options` backend configuration, a functioning target C library.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. The integration point is target runtime behavior observed through return codes, `abort`, or `assert`.

## Risks
Runtime tests can fail because environment or ABI issues as well as compiler bugs, especially with floating point, endianness, or library availability in play. ISA-extension tests require matching toolchain support and target configuration; otherwise they may skip or fail for setup reasons rather than backend logic.

## Test/Build Signals
Option surface: `dg-options "-mloongson-mmi -mhard-float -mno-micromips -mno-mips16 -flax-vector-conversions (REQUIRES_STDLIB)"`. Target gating: `dg-require-effective-target mips_nanlegacy`. Runtime oracle: mismatch triggers `abort`/`assert`; success is silent or prints a minimal confirmation string.
