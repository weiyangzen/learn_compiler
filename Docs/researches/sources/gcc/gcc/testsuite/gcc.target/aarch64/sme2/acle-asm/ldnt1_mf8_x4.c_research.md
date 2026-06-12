# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/ldnt1_mf8_x4.c

## Purpose
This file is a GCC AArch64 SME2 ACLE assembly test for the `svldnt1_mf8_x4` intrinsic family and its overloaded companion `svldnt1_x4`. It verifies that the compiler lowers a non-temporal load of `mfloat8_t` elements into `ldnt1b` with the expected predicate and tuple-register form for a four-vector tuple result.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT(...)` is the only executable test harness construct in the file; each invocation defines one probe function and couples source expressions with an expected assembly regex.
- `svmfloat8x4_t` is the returned tuple data structure, while `mfloat8_t` is the element type used to drive the typed intrinsic overloads.
- `svldnt1_mf8_x4` and `svldnt1_x4` are tested in parallel in every case so the type-specific and overloaded spellings are expected to codegen identically.
- The file exercises predicate-as-counter operands such as `pn8`, aliasing cases for `pn0`/`pn7`/`pn15`, and VL-dependent offset helpers such as `svcntb`, `svcnth`, `svcntw`, or `svcntd` embedded directly in pointer expressions.

## Control Flow
- The test stream starts with `base` and `index` cases, checking bare base addressing and byte-granular register-index addressing without an explicit shift.
- It then covers constant positive offsets `1, 2, 3, 4, 28, 32` and negative offsets `1, 2, 3, 4, 32, 36` in VL units, distinguishing encodable forms from fallback sequences that may use `incb`/`decb`, `addvl`, or a temporary register.
- Register-allocation probes `z17`, `z22`, and `z28` confirm that tuple placement either lands directly in the requested register block or is repaired with up to four repair moves when the destination tuple starts at a non-contiguous register.
- Predicate alias probes for `pn0`, `pn7`, and `pn15` ensure the compiler copies low predicates into an allowed `pn8`-`pn15` name when needed.
- The `vnum` half repeats the same matrix for vector-number addressing: zero and constant offsets `0, 1, 2, 3, 4, 28, 32`, negative offsets `1, 2, 3, 4, 32, 36`, plus the `x1` variable-vector-number case that accepts either `madd` or `mul`-based address formation.

## Dependencies
- The only direct source dependency is `#include "test_sme2_acle.h"`, which supplies the `TEST_LOAD_COUNT` macro and the ACLE naming context used by the file.
- The DejaGnu directive `dg-final { check-function-bodies ... -DCHECK_ASM ... }` makes the file depend on GCC testsuite infrastructure that recompiles the source in assembly-check mode.
- The effective target excludes `ilp32`, so successful execution also depends on an AArch64 LP64 configuration with SME2 ACLE support enabled by the surrounding testsuite harness.

## Integration Points
- The file integrates with GCC's AArch64 backend by checking the final instruction selection and addressing-mode formation rather than runtime semantics.
- It also integrates with the ACLE overload-resolution layer because every probe pairs the type-specific spelling with the generic overloaded spelling and expects identical machine code.
- The regex comments are consumed by `check-function-bodies`, so the file is part of the testsuite's assembly-pattern contract rather than a standalone unit test.

## Risks
- Regexes intentionally allow multiple legal lowering strategies in some places, which prevents false failures but can also hide backend changes that are technically valid yet suboptimal.
- Large negative VL offsets rely on `addvl` or a scratch-register fallback; those paths are easy to regress if address canonicalization changes.
- Out-of-range positive VL offsets rely on a non-literal fallback sequence, so tightening or changing that sequence can break the test even when behavior remains correct.
- Predicate-number aliasing is architecture-specific; mishandling low predicate operands can silently produce invalid `pn` register usage or extra moves.
- The variable `vnum` case accepts two address-formation shapes, so future alternatives outside those regexes would need the test updated even if the codegen is correct.

## Test/Build Signals
- Build signal: the file is compile-only and succeeds when GCC can preprocess the ACLE intrinsics, lower them for SME2, and satisfy `check-function-bodies` under `-DCHECK_ASM`.
- Test signal: there are `31` `TEST_LOAD_COUNT` probes, covering base/index, immediate VL offsets, destination-register relocation, predicate aliasing, and `vnum` addressing in one translation unit.
- Failure signature: regressions typically appear as assembly mismatches in the `dg-final` body checker rather than link or runtime failures, which makes the file a narrow codegen regression detector.
