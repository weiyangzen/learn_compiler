# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/args_5_be_f64.c

## Purpose
Checks SVE PCS argument passing and stack/register layout for a specific mix of tuple vectors, predicates, and address operands. The active DejaGNU mode is `compile`. Compilation is driven with `-O -mbig-endian -fno-stack-clash-protection -g`.

## Important APIs/Data Structures
- SVE data types touched: `svfloat64x4_t`, `svfloat64x3_t`, `svfloat64x2_t`, `svfloat64_t` (double-precision scalable vector), `svbool_t` (predication mask type).
- Defined entry points/helpers: `callee`, `caller`.
- SVE intrinsics used: `svst2` (predicated 2-vector structured store intrinsic), `svst4` (predicated 4-vector structured store intrinsic), `svst3` (predicated 3-vector structured store intrinsic), `svst1_f64` (predicated single-vector store intrinsic), `svptrue_b8` (full predicate over byte lanes), `svld4_vnum_f64` (predicated 4-vector structured load intrinsic), `svld3_vnum_f64` (predicated 3-vector structured load intrinsic), `svld2_vnum_f64` (predicated 2-vector structured load intrinsic), `svld1_vnum_f64` (predicated single-vector load intrinsic), `svptrue_pat_b8` (patterned predicate over byte lanes), `svptrue_pat_b16` (patterned predicate over halfword lanes), `svptrue_pat_b32` (patterned predicate over word lanes).
- Assembly operations under test: `ld4d` (4-way structured doubleword load), `ld3d` (3-way structured doubleword load), `ld1d` (doubleword SVE load), `mov` (move), `ld2d` (2-way structured doubleword load), `ptrue` (all-true predicate creation).
- Attributes/signals in source: `noipa`.

## Control Flow
- The file enables SVE ACLE declarations via `#pragma GCC aarch64 "arm_sve.h"` and then drives direct intrinsic calls.
- Final `scan-assembler` directives (10 total) define success by requiring or forbidding specific opcodes, addressing modes, or tuple-memory forms.
- `check-function-bodies` is used, so control-flow expectations are expressed as regex-style whole-function assembly bodies rather than isolated opcode counts.

## Dependencies
- ACLE dependency: `arm_sve.h` is enabled through the local pragma rather than a normal include.
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O -mbig-endian -fno-stack-clash-protection -g`.
- Target gating: `lp64`.

## Integration Points
- The callee/caller pair is the key ABI integration surface: one side materializes the PCS contract and the other forces GCC to marshal values through registers and stack slots.
- Direct ACLE intrinsic use makes the file sensitive to both frontend SVE typing and backend lowering decisions.
- Assembler regexes are the final integration point with DejaGNU; they encode the contract between middle-end vectorization decisions and AArch64 code generation.

## Risks
- ABI tests are brittle against harmless prologue/epilogue reshaping, register-allocation changes, or updated debug/stack-clash behavior.

## Test/Build Signals
- Mode: `compile`.
- Options: `-O -mbig-endian -fno-stack-clash-protection -g`.
- Assembler checks: `ld4d`, `ld3d`, `ld1d`, `mov`, `ld2d`, `ptrue` across 10 final scan directives.
- Body-level regex checking is enabled with `check-function-bodies`.
