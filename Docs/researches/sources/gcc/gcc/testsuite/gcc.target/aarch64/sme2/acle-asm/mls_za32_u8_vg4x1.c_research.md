# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/mls_za32_u8_vg4x1.c

## Purpose
This file is a focused GCC AArch64 SME2 ACLE assembly test for `mls_za32_u8_vg4x1`. It verifies that the multiply-subtract intrinsics in this shape lower to `umlsll` (operation verified by regex comments) while preserving the expected ZA tile row selection, vector-group width, and register grouping patterns for No file-local `#pragma GCC target` override was present..

## Important APIs/Data Structures
The source is organized around single-vector-group `TEST_ZA_X1` wrappers. The wrapper calls target ACLE entry points named directly in the test invocations, and the visible data-shape contracts in this file are the SVE/SME tuple or vector types `svuint8_t` together with ZA row selectors carried in scalar `w` registers and, for lane forms, immediate lane indices.

## Control Flow
There is no algorithmic runtime flow; the file is a catalog of tiny wrapper functions whose only purpose is to force specific code-generation situations. Across those wrappers, the expected flow is: materialize or reuse a ZA row index, issue the target SME instruction, and return. The coverage emphasis in this file is uses high-numbered source registers such as `z16+` to verify register remapping and copy insertion when architectural encoding constraints apply; checks the boundary between encodable tile offsets and synthesized address arithmetic by mixing direct row-index forms with `add`/`sub` expansion cases. Supporting setup patterns in the expected assembly include `mov` setup patterns (5 occurrences in the regex comments); positive tile-row offset materialization via `add` (5 occurrences); negative/previous-row addressing via `sub` (1 occurrences).

## Dependencies
The only direct source dependency visible here is `test_sme2_acle.h`, plus the file-local target-feature selection and DejaGNU directives. From the include and macro usage alone, the file depends on external macro definitions for `TEST_ZA_X1` and any companion variants, and on a testsuite environment capable of compiling AArch64 SME2 ACLE code. File-local build directives observed here: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`

## Integration Points
includes `test_sme2_acle.h`, so the concrete wrapper-function definitions and the `check-function-bodies` test harness are supplied externally by the ACLE asm testsuite support layer; integrates with DejaGNU through file-local `dg-*` directives that decide whether the file is assembled or only compiled and that trigger the body matcher at end of test

## Risks
The test is regex-driven, so it can miss semantically wrong codegen if the emitted assembly still matches the expected textual shape. Because the file is isolated to one mnemonic/type/shape combination, regressions in neighboring SME2 forms need separate companion tests to be caught.

## Test/Build Signals
`check-function-bodies` is the primary pass/fail signal, comparing emitted function bodies against the block comments when compiled with `-DCHECK_ASM`. The observable wrapper inventory in this file is `15` test functions, headed by `mls_0_z0_z0`, `mls_w0_z0_z3`, `mls_w7_z0_z3`. Observed wrapper/data signatures use svuint8_t.
