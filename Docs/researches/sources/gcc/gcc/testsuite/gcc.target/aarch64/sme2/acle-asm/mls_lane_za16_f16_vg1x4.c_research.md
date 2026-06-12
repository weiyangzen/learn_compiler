# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/mls_lane_za16_f16_vg1x4.c

## Purpose
This file is a focused GCC AArch64 SME2 ACLE assembly test for `mls_lane_za16_f16_vg1x4`. It verifies that the multiply-subtract intrinsics in this shape lower to `fmls` (floating-point multiply-subtract into ZA) while preserving the expected ZA tile row selection, vector-group width, and register grouping patterns for AArch64 SME FP16 lane or vector multiply-subtract support.

## Important APIs/Data Structures
The source is organized around lane-selecting `TEST_ZA_LANE` wrappers; special `TEST_ZA_LANE_Z15` coverage for the call-clobber-sensitive `z15` case. The wrapper calls target ACLE entry points named directly in the test invocations, and the visible data-shape contracts in this file are the SVE/SME tuple or vector types `svfloat16x4_t` together with ZA row selectors carried in scalar `w` registers and, for lane forms, immediate lane indices.

## Control Flow
There is no algorithmic runtime flow; the file is a catalog of tiny wrapper functions whose only purpose is to force specific code-generation situations. Across those wrappers, the expected flow is: materialize or reuse a ZA row index, issue the target SME instruction, and return. The coverage emphasis in this file is exercises immediate lane selection values up to `7` as encoded in the function names and intrinsic arguments; contains dedicated `z15` cases that force extra register-move or stack-save scaffolding in the expected assembly; uses high-numbered source registers such as `z16+` to verify register remapping and copy insertion when architectural encoding constraints apply; checks the boundary between encodable tile offsets and synthesized address arithmetic by mixing direct row-index forms with `add`/`sub` expansion cases. Supporting setup patterns in the expected assembly include `mov` setup patterns (11 occurrences in the regex comments); positive tile-row offset materialization via `add` (1 occurrences); negative/previous-row addressing via `sub` (1 occurrences); temporary save/restore sequences around `z15`-sensitive forms.

## Dependencies
The only direct source dependency visible here is `test_sme2_acle.h`, plus the file-local target-feature selection and DejaGNU directives. From the include and macro usage alone, the file depends on external macro definitions for `TEST_ZA_LANE` and any companion variants, and on a testsuite environment capable of compiling AArch64 SME2 ACLE code. File-local build directives observed here: `/* { dg-do assemble { target aarch64_asm_sme-f16f16_ok } } */`; `/* { dg-do compile { target { ! aarch64_asm_sme-f16f16_ok } } } */`; `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`

## Integration Points
includes `test_sme2_acle.h`, so the concrete wrapper-function definitions and the `check-function-bodies` test harness are supplied externally by the ACLE asm testsuite support layer; integrates with DejaGNU through file-local `dg-*` directives that decide whether the file is assembled or only compiled and that trigger the body matcher at end of test; binds directly to GCC target-feature selection through `#pragma GCC target("+sme-f16f16")`

## Risks
The test is regex-driven, so it can miss semantically wrong codegen if the emitted assembly still matches the expected textual shape. Special-case `z15` save/restore expectations are brittle with respect to backend register-allocation or prologue strategy changes. Lane-coverage is sampled rather than exhaustive; failures in untested lane values with the same element width could slip through. Because the file is isolated to one mnemonic/type/shape combination, regressions in neighboring SME2 forms need separate companion tests to be caught.

## Test/Build Signals
The file conditionally requires real assembly when the target advertises the needed SME feature predicate. It also has a compile-only fallback path when that assembler feature predicate is unavailable. `check-function-bodies` is the primary pass/fail signal, comparing emitted function bodies against the block comments when compiled with `-DCHECK_ASM`. The observable wrapper inventory in this file is `10` test functions, headed by `mls_lane_0_z0_z4_0`, `mls_lane_w0_z0_z7_1`, `mls_lane_w8_z28_z4_2`. Observed wrapper/data signatures use svfloat16x4_t.
