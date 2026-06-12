# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/ld1_bf16_x4.c

## Purpose
This file checks `svld1_bf16_x4`, `svld1_x4`, `svld1_vnum_bf16_x4`, `svld1_vnum_x4` tuple-load lowering for bfloat16 elements in `x4` groups, ensuring the compiler chooses canonical `ld1h` addressing forms rather than falling back to less specific code sequences.

## Important APIs/Data Structures
- Macro harness: `TEST_LOAD_COUNT`.
- ACLE intrinsics exercised: `svld1_bf16_x4`, `svld1_x4`, `svcnth`, `svld1_vnum_bf16_x4`, `svld1_vnum_x4`.
- Key vector/scalar types visible in the file: `svbfloat16x4_t`, `bfloat16_t`.
- Expected AArch64 instruction forms: `ld1h`.

## Control Flow
Each `TEST_LOAD_COUNT` instantiation is a single load expression with no control branches. The file walks the same intrinsic through base-address, indexed-address, positive and negative vector-length scaling, `vnum` forms, predicate remapping, and destination tuple relocation cases so the emitted address arithmetic is visible in assembly.

## Dependencies
- `#include "test_sme2_acle.h"` supplies the local test macros used to materialize the wrapper functions and expose them to the testsuite harness.
- DejaGNU directives in the file: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" { target { ! ilp32 } } } }`.

## Integration Points
- The file integrates with the GCC AArch64 testsuite through `check-function-bodies`, so its contract is the emitted assembly text rather than runtime output.
- It exercises the ACLE-to-backend mapping path: typed intrinsics and overloaded spellings are expected to converge on the same instruction selection.
- Load tests tie into address-mode selection, so they exercise both intrinsic lowering and AArch64 memory operand formation.

## Risks
- Coverage includes immediate and synthesized addressing (`incb`, `decb`, `addvl`) when offsets fit or overflow the direct `mul vl` encoding window.
- High destination tuples and remapped predicates (`pn0`, `pn7`, `pn15`) are exercised to catch tuple-move and predicate-copy regressions.
- Addressing tests depend on exact code-shape choices such as `incb`, `decb`, `addvl`, or direct `mul vl` forms; backend cost-model changes can break these checks even when semantics stay correct.
- The `! ilp32` gate means the file does not signal how the same intrinsic behaves under ILP32, so ABI-specific regressions could escape here.

## Test/Build Signals
- Build gating present in-file: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" { target { ! ilp32 } } } }`.
- The file emits 33 checked wrapper functions through `TEST_LOAD_COUNT`.
- Primary assembly mnemonics under test: `ld1h`.
- Scenario coverage spans base/index addressing, positive and negative VL-scaled offsets, `vnum` forms, predicate remapping, and high destination tuples.
