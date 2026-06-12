# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/args_11_sc.c

## Purpose
Checks SVE PCS argument passing and stack/register layout for a specific mix of tuple vectors, predicates, and address operands. The active DejaGNU mode is `run`. Compilation is driven with `-O0 -fstack-clash-protection -g`.

## Important APIs/Data Structures
- SVE data types touched: `svbool_t` (predication mask type), `svint8_t` (signed 8-bit scalable vector), `svuint16x4_t`, `svfloat32x3_t`, `svint64x2_t`.
- Defined entry points/helpers: `callee`, `main`.
- SVE intrinsics used: `svptrue_b8` (full predicate over byte lanes), `svptest_any`, `sveor_z`, `svptrue_pat_b8` (patterned predicate over byte lanes), `svcmpne`, `svindex_s8`, `svget4`, `svindex_u16`, `svget3`, `svdup_f32` (duplicate float scalar into vector), `svget2`, `svindex_s64`.
- Attributes/signals in source: `noipa`.

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.
- It contains 11 explicit conditional branches that drive predication, masking, or select-style lowering.
- Runtime validation ends in `__builtin_abort` on mismatch, so success depends on computed values as well as successful compilation.

## Dependencies
- System headers: `<arm_sve.h>`.
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O0 -fstack-clash-protection -g`.
- Target gating: `aarch64_sve_hw`.

## Integration Points
- The callee/caller pair is the key ABI integration surface: one side materializes the PCS contract and the other forces GCC to marshal values through registers and stack slots.
- Direct ACLE intrinsic use makes the file sensitive to both frontend SVE typing and backend lowering decisions.

## Risks
- ABI tests are brittle against harmless prologue/epilogue reshaping, register-allocation changes, or updated debug/stack-clash behavior.

## Test/Build Signals
- Mode: `run`.
- Options: `-O0 -fstack-clash-protection -g`.
- Runtime signal: abort-on-mismatch via `__builtin_abort`.
