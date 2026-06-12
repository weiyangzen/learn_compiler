# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/cvtn_mf8_f32_x4.c

## Purpose
This file checks conversion intrinsics such as `svcvtn_mf8_f32_x4_fpm`, `svcvtn_mf8_fpm`, making sure GCC selects `fcvtn` for the tuple width and operand types encoded by the file name. The file also verifies `fpmr` programming around the conversion.

## Important APIs/Data Structures
- Macro harness: `TEST_X4_NARROW`.
- ACLE intrinsics exercised: `svcvtn_mf8_f32_x4_fpm`, `svcvtn_mf8_fpm`.
- Key vector/scalar types visible in the file: `svfloat32x4_t`, `svmfloat8_t`.
- Expected AArch64 instruction forms: `fcvtn`.

## Control Flow
All generated test functions are linear wrappers around one conversion expression. The file varies source and destination tuple placement across low registers, high registers, and register groups that force move shuffles, which lets the `check-function-bodies` patterns verify both the primary conversion instruction and the surrounding register-motion strategy.

## Dependencies
- `#include "test_sme2_acle.h"` supplies the local test macros used to materialize the wrapper functions and expose them to the testsuite harness.
- DejaGNU directives in the file: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`, `{ dg-do assemble { target { aarch64_asm_fp8_ok } } }`, `{ dg-do compile { target { ! { aarch64_asm_fp8_ok } } } }`.
- Target tuning inside the source: `#pragma GCC target "+fp8"`.

## Integration Points
- The file integrates with the GCC AArch64 testsuite through `check-function-bodies`, so its contract is the emitted assembly text rather than runtime output.
- It exercises the ACLE-to-backend mapping path: typed intrinsics and overloaded spellings are expected to converge on the same instruction selection.
- FP8 variants additionally integrate with control-register sequencing via `fpmr` setup before the arithmetic or conversion instruction.

## Risks
- The biggest risk is silent fallback to the wrong narrowing or widening instruction, especially when generic overloaded spellings are used beside the typed ACLE names.
- High-register tuple cases (`z18`, `z21`, `z23`, `z28`, `z29`) are included because they often trigger extra moves and expose grouping bugs.
- `x2` versus `x4` tuple width is part of the contract, so tuple-lane packing regressions should show up in these files.
- Overloaded and typed intrinsic spellings are checked against the same mnemonic; if overload resolution changes, these tests can expose mismatches quickly.
- High-register tuple cases rely on move shuffles that are intentionally loose in some patterns, so a backend regression might still pass if it preserves only the broad shape.

## Test/Build Signals
- Build gating present in-file: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`, `{ dg-do assemble { target { aarch64_asm_fp8_ok } } }`, `{ dg-do compile { target { ! { aarch64_asm_fp8_ok } } } }`.
- The file emits 6 checked wrapper functions through `TEST_X4_NARROW`.
- Primary assembly mnemonics under test: `fcvtn`.
- Scenario coverage spans low-register groups, high-register groups that force moves, and both typed and overloaded intrinsic spellings for the same operation.
