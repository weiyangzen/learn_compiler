# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/cntp_c8.c

## Purpose
This file validates `svcntp_c8` predicate-count lowering for byte granularity, checking that 4 macro-generated functions emit `cntp` with the expected `vlx2` or `vlx4` multiplicity and the requested predicate register.

## Important APIs/Data Structures
- Macro harness: `TEST_COUNT_PN`.
- ACLE intrinsics exercised: `svcntp_c8`.
- Expected AArch64 instruction forms: `cntp`.

## Control Flow
Each `TEST_COUNT_PN` instance expands to a straight-line function that evaluates one `svcntp_c8` expression and returns its scalar result. The sequence is branch-free: load the incoming predicate operand, issue `cntp`, and `ret`. The individual cases only vary the destination GPR, the source `pn` register, and the vector-length multiplier.

## Dependencies
- `#include "test_sme2_acle.h"` supplies the local test macros used to materialize the wrapper functions and expose them to the testsuite harness.
- DejaGNU directives in the file: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.

## Integration Points
- The file integrates with the GCC AArch64 testsuite through `check-function-bodies`, so its contract is the emitted assembly text rather than runtime output.
- It exercises the ACLE-to-backend mapping path: typed intrinsics and overloaded spellings are expected to converge on the same instruction selection.

## Risks
- Coverage focuses on `pn0`, `pn7`, `pn8`, and `pn15`, with both `vlx2` and `vlx4` immediates.
- The test is sensitive to predicate-register numbering and to the mapping between the ACLE count argument and the encoded `vlxN` suffix.
- The test only checks code shape, so it would not catch a semantic bug that still prints the same `cntp` mnemonic with the same operands.

## Test/Build Signals
- Build gating present in-file: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.
- The file emits 4 checked wrapper functions through `TEST_COUNT_PN`.
- Primary assembly mnemonics under test: `cntp`.
- Scenario coverage spans multiple predicate registers and both encoded vector-length multipliers present in the source.
