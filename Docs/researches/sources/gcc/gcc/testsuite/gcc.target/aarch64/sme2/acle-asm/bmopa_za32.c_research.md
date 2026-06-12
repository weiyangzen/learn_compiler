# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/bmopa_za32.c

## Purpose
This file tests SME2 ACLE lowering for `bmopa` updates into ZA32. It verifies that predicate-pair selection, ZA tile index selection, and source-vector ordering survive the trip from ACLE syntax to a single `bmopa` instruction.

## Important APIs/Data Structures
- Macro harness: `TEST_UNIFORM_ZA` with case functions `bmopa_za32_u32_0_p0_p1_z0_z1, bmopa_za32_u32_0_p1_p0_z1_z0, bmopa_za32_u32_3_p0_p1_z0_z1`.
- Key intrinsics: `svuint32_t, svbmopa_za32_u32_m, svbmopa_za32_m`.
- The central data structure is the ZA accumulator state referenced by the `TEST_UNIFORM_ZA` helpers.

## Control Flow
There are only three macro-generated functions, but they cover the essential permutations: one canonical operand order, one reversed predicate/vector order, and one nonzero ZA tile index. Each function is a leaf and is validated purely by `check-function-bodies`.

## Dependencies
- Depends on `test_sme2_acle.h` for the ZA test harness macros.
- No additional headers or pragmas appear in the file body.

## Integration Points
This connects the ACLE builtin surface for boolean matrix operations to the SME2 backend's ZA tile operand printing and predicate register handling.

## Risks
Coverage is intentionally small, so it is best seen as a smoke test. It does not explore larger predicate combinations or runtime matrix semantics.

## Test/Build Signals
- Includes: `test_sme2_acle.h`.
- Macro harnesses used: `TEST_UNIFORM_ZA` across 3 named cases.
- Uses `check-function-bodies` to match complete emitted asm blocks instead of only spot-checking mnemonics.
- Representative matched asm mnemonics: `bmopa, ret`.
