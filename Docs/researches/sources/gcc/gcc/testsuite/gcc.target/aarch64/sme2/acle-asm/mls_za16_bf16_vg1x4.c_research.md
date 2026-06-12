# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/mls_za16_bf16_vg1x4.c

## Purpose
This file is a focused GCC AArch64 SME2 ACLE assembly test for `mls_za16_bf16_vg1x4`. It verifies that the multiply-subtract intrinsics in this shape lower to `bfmls` (bfloat16 multiply-subtract into ZA) while preserving the expected ZA tile row selection, vector-group width, and register grouping patterns for AArch64 SME BF16 lane multiply-subtract support.

## Important APIs/Data Structures
The source is organized around multi-vector-group `TEST_ZA_XN` wrappers; single-source `TEST_ZA_SINGLE` wrappers; special `TEST_ZA_SINGLE_Z15` coverage for the call-clobber-sensitive `z15` case. The wrapper calls target ACLE entry points named directly in the test invocations, and the visible data-shape contracts in this file are the SVE/SME tuple or vector types `svbfloat16x4_t` together with ZA row selectors carried in scalar `w` registers and, for lane forms, immediate lane indices.

## Control Flow
There is no algorithmic runtime flow; the file is a catalog of tiny wrapper functions whose only purpose is to force specific code-generation situations. Across those wrappers, the expected flow is: materialize or reuse a ZA row index, issue the target SME instruction, and return. The coverage emphasis in this file is includes explicit misaligned-register scenarios whose correctness is deferred to the assembler rather than over-specified in the regex; contains dedicated `z15` cases that force extra register-move or stack-save scaffolding in the expected assembly; uses high-numbered source registers such as `z16+` to verify register remapping and copy insertion when architectural encoding constraints apply; checks the boundary between encodable tile offsets and synthesized address arithmetic by mixing direct row-index forms with `add`/`sub` expansion cases. Supporting setup patterns in the expected assembly include `mov` setup patterns (5 occurrences in the regex comments); positive tile-row offset materialization via `add` (2 occurrences); negative/previous-row addressing via `sub` (2 occurrences); temporary save/restore sequences around `z15`-sensitive forms.

## Dependencies
The only direct source dependency visible here is `test_sme2_acle.h`, plus the file-local target-feature selection and DejaGNU directives. From the include and macro usage alone, the file depends on external macro definitions for `TEST_ZA_XN` and any companion variants, and on a testsuite environment capable of compiling AArch64 SME2 ACLE code. File-local build directives observed here: `/* { dg-do assemble { target aarch64_asm_sme-b16b16_ok } } */`; `/* { dg-do compile { target { ! aarch64_asm_sme-b16b16_ok } } } */`; `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`

## Integration Points
includes `test_sme2_acle.h`, so the concrete wrapper-function definitions and the `check-function-bodies` test harness are supplied externally by the ACLE asm testsuite support layer; integrates with DejaGNU through file-local `dg-*` directives that decide whether the file is assembled or only compiled and that trigger the body matcher at end of test; binds directly to GCC target-feature selection through `#pragma GCC target("+sme-b16b16")`

## Risks
The test is regex-driven, so it can miss semantically wrong codegen if the emitted assembly still matches the expected textual shape. Misaligned register-group cases intentionally rely on the assembler for final validation, which narrows what the source-level regex can assert. Special-case `z15` save/restore expectations are brittle with respect to backend register-allocation or prologue strategy changes. Because the file is isolated to one mnemonic/type/shape combination, regressions in neighboring SME2 forms need separate companion tests to be caught.

## Test/Build Signals
The file conditionally requires real assembly when the target advertises the needed SME feature predicate. It also has a compile-only fallback path when that assembler feature predicate is unavailable. `check-function-bodies` is the primary pass/fail signal, comparing emitted function bodies against the block comments when compiled with `-DCHECK_ASM`. The observable wrapper inventory in this file is `17` test functions, headed by `mls_0_z0_z0`, `mls_w0_z0_z0`, `mls_w8_z0_z4`. Observed wrapper/data signatures use svbfloat16x4_t.
