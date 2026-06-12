# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/stnt1_u16_x2.c

## Purpose
This file verifies that the ACLE non-temporal store family for `stnt1_u16_x2` lowers to the expected `stnt1` instruction forms on AArch64 SVE2.1, covering contiguous tuple stores, pointer arithmetic, predicate-number aliases, register-group placement, and `vnum` addressing.

## Important APIs/Data Structures
- Test macros: `TEST_STORE_COUNT` drive per-case wrapper generation and assembly matching.
- ACLE entry points: `svstnt1`, `svstnt1_u16_x2`, `svstnt1_vnum`, `svstnt1_vnum_u16_x2`. The file uses both typed names and overloaded aliases.
- Data model: tuple vector types, scalar element pointers, predicate-number operands such as `pn8`, and vector-count helpers like `svcnt*` encoded through the call expressions.

## Control Flow
The file is linear. After target setup, each `TEST_STORE_COUNT` block defines one wrapper function and pairs it with a regex for the emitted body. The cases walk from base addressing to indexed addressing, then positive and negative `svcnt*`-scaled displacements, then register-group starting positions and predicate-number alias moves, and finally `svstnt1_vnum*` forms that express the same addressing as explicit vector-number offsets. In total the file defines 26 named checks, starting with `stnt1_u16_base` and ending with `stnt1_vnum_u16_x1`.

## Dependencies
- `#include "test_sve_acle.h"` supplies the `TEST_*` macros and the check harness symbols used throughout the file.
- Target pragmas enable `+sve2p1`, `+sme2` for files that need SVE2.1 or BF16-specific instruction availability.
- The file depends on the AArch64 ACLE frontend, the SVE-capable backend, and regex-based assembly body checking rather than runtime execution.

## Integration Points
This source sits at the interface between the ACLE header surface and GCC’s AArch64 code generator. It verifies that typed tuple-store intrinsics and the overloaded convenience names collapse to the same opcode family, that address expressions are normalized into legal `mul vl`, `incb`, `decb`, or `addvl` forms, and that predicate-number aliases are copied correctly before instruction emission.

## Risks
- The tests are regex-based assembly checks, so harmless instruction scheduling or address-canonicalization changes can force updates even when semantics stay correct.
- Boundary immediates such as the largest accepted scaled displacement are baked into the file; backend changes around folding or materialization could flip which cases use direct addressing versus temporary registers.

## Test/Build Signals
- `check-function-bodies` is the decisive signal: passing means each generated function body matched the expected regex for the opcode sequence.
- Build requirements come from the in-file target pragmas: `+sve2p1`, `+sme2`.
