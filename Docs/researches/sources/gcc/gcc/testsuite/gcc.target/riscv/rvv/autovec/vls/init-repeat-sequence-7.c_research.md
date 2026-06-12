# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/init-repeat-sequence-7.c

## Purpose
This file applies the alternating repeat-sequence initialization test to `_Float16` vectors. It checks that half-precision fixed-length vectors can be constructed efficiently from two alternating scalar values under RVV with `zvfh` enabled.

## Important APIs/Data Structures
The file relies on `DEF_REPEAT` from `def.h` and instantiates `_Float16` vector families from `v4hf` through `v2048hf`. Every macro call preserves the same `var0, var1` alternating pattern.

## Control Flow
No explicit function logic appears in the file. The DejaGnu flow is compile-only under `-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -mrvv-max-lmul=m8`, then an assembler check for `vmv.v.x` exactly 10 times and a negative check for `vmv1r.v`.

## Dependencies
The visible dependency surface consists of `def.h`, DejaGnu directives, and the RVV half-precision-capable target configuration via `zvfh`. Since `def.h` was not part of the allowed list, the report limits itself to observable call patterns and directives.

## Integration Points
This case connects half-precision scalar handling to RVV fixed-length vector construction. It is important because `_Float16` support depends on target ISA features that are not needed by the integer repeat tests.

## Risks
The instruction-count assertion is brittle if GCC starts lowering some `_Float16` repeat cases through different move or load sequences. The test also depends on `zvfh`, so configuration drift in target flags would invalidate the scenario rather than just change performance.

## Test/Build Signals
The file passes when it compiles successfully for RV64GCV with `zvfh`, emits 10 `vmv.v.x` instructions in the final assembly, and emits no `vmv1r.v`.
