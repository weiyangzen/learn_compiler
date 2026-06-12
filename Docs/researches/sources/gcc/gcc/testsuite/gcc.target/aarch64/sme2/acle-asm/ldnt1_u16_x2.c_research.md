# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/ldnt1_u16_x2.c

## Purpose

This file is a GCC AArch64 SME2 ACLE code-generation test for non-temporal tuple loads of unsigned 16-bit elements. It validates the typed and overloaded `svldnt1` entry points such as `svldnt1_u16_x2, svldnt1_x2, svldnt1_vnum_u16_x2, svldnt1_vnum_x2` against the `ldnt1h` instruction form for x2 tuple results.

## Important APIs/Data Structures

Macro entry points: `TEST_LOAD_COUNT`.

ACLE intrinsics used: `svldnt1_u16_x2`, `svldnt1_x2`, `svcnth`, `svldnt1_vnum_u16_x2`, `svldnt1_vnum_x2`.

Primary vector/scalar types referenced: `svuint16x2_t`, `uint16_t`.

Representative generated test wrappers: `ldnt1_u16_base`, `ldnt1_u16_index`, `ldnt1_u16_1`, `ldnt1_u16_2`, `ldnt1_u16_14`, `ldnt1_u16_16` ...

## Control Flow

The file expands into 26 independent test wrappers via `TEST_LOAD_COUNT`. Each wrapper performs one `svldnt1` or `svldnt1_vnum` call and immediately returns, so there are no loops or branches. The cases sweep base addressing, register-indexed addressing, positive and negative VL-scaled offsets, register-allocation pressure on destinations like `z17`/`z22`/`z28`, and predicate aliases such as `pn0`, `pn7`, and `pn15`.

## Dependencies

Header dependency: `test_sme2_acle.h` provides the macro scaffolding and ACLE declarations consumed by this source.

## Integration Points

Integration points are the AArch64 SME2 ACLE front end, overload resolution between typed and generic `svldnt1` entry points, and the backend patterns that turn VL-scaled pointer arithmetic into `ldnt1*` addressing modes. The inline regex comments are consumed by the testsuite harness to match emitted assembly.

## Risks

The test is sensitive to backend address canonicalization and tuple register allocation. Small codegen changes can still be valid if they preserve the allowed regex alternatives, but a missed `incb`/`decb`/`addvl` fold, wrong VL scaling, or mismatch between typed and overloaded intrinsics would break the intended coverage.

## Test/Build Signals

Assembly is validated against these mnemonics or helpers: `ldnt1h`, `ret`, `incb`, `decb`, `addvl`, `mov`.

The file contributes 26 wrapper test case(s): `ldnt1_u16_base`, `ldnt1_u16_index`, `ldnt1_u16_1`, `ldnt1_u16_2`, `ldnt1_u16_14`, `ldnt1_u16_16`, `ldnt1_u16_m1`, `ldnt1_u16_m2` ...
