# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/sel_u32_x4.c

## Purpose
This file is a GCC AArch64 SME2 ACLE assembly test for `svsel_u32_x4` on `svuint32x4_t`. It checks that tuple select operations over 32-bit unsigned lanes lower to `sel` operating on a four-register tuple, while the generic `svsel` overload produces the same code shape.

## Important APIs/Data Structures
- Tuple type: `svuint32x4_t` with destination tuple rooted at `z0`.
- ACLE entry points under test: `svsel_u32_x4` and generic `svsel`.
- Predicate tuple inputs exercised directly or via remap: `pn0`, `pn7`, `pn8`, `pn15`.
- Assembly operations asserted by comments: `mov`, `sel`, `ret`.

## Control Flow
- The file defines 7 `TEST_XN` wrappers; each wrapper is a single intrinsic call plus an assembly regexp comment that `check-function-bodies` matches after compilation.
- Early cases verify predicate alias remapping from low-numbered predicates into legal tuple predicates before `sel`.
- Later cases stress overlapping tuple register groups and forced tuple moves around `sel` so the backend preserves semantics when sources and destinations share registers.
- The named scenarios are `sel_z0_pn0_z0_z4` through `sel_z23_pn15_z0_z18`; together they cover base tuple selection, alternate predicate numbers, and awkward source/destination tuple placements.

## Dependencies
- Includes `test_sme2_acle.h`, which supplies the `TEST_XN` harness macro and common SME2 test scaffolding.
- Relies on GCC testsuite `dg-final` machinery via `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.
- Requires compiler support for AArch64 SME2 ACLE tuple types, tuple predicates, and the `sel` tuple instruction form.

## Integration Points
This file plugs into the GCC AArch64 ACLE asm testsuite as a compile-only leaf. A failure here points at overload resolution, tuple register allocation, predicate remapping, or final assembly printing for SME2 tuple-select operations.

## Risks
- The expected bodies are regex-based, so backend refactorings that emit equivalent but differently ordered move sequences can fail the test even if codegen stays correct.
- Coverage is narrow: it validates isolated wrappers only, not interaction with surrounding control flow or optimization passes across larger functions.
- The overlap-heavy cases are the most fragile because they depend on exact tuple move patterns as well as the final `sel`.

## Test/Build Signals
The primary signal is `check-function-bodies` under `-DCHECK_ASM`; there is no runtime execution path. Passing means the compiler emitted the expected `sel`-based tuple body for all 7 wrappers in `sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/sel_u32_x4.c`.
