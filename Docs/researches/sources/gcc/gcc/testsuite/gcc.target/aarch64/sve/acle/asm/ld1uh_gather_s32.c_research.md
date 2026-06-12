# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/ld1uh_gather_s32.c

## Purpose
This file is an AArch64 SVE ACLE assembly-regression test for `ld1uh` behavior. Its job is to verify gather load coverage across base-vector, scalar base + vector offset, and scalar base + vector index addressing forms and to prove that GCC lowers the chosen intrinsic calls into the expected `ld1h` encodings for halfword loads that are widened to the destination lane type.
The source is intentionally declarative: it pairs regex comments with macro-generated wrappers so the testsuite can detect backend regressions in addressing-mode selection without relying on runtime execution.

## Important APIs/Data Structures
- Uses `TEST_LOAD_GATHER_SZ, TEST_LOAD_GATHER_ZS` macro scaffolding to declare small wrapper functions and compare expected assembly comments against emitted code.
- The core ACLE entry points under test are `svint32_t`, `svld1uh_gather_index_s32`, `svld1uh_gather_offset_s32`, `svld1uh_gather_s32`, `svld1uh_gather_s32index_s32`, `svld1uh_gather_s32offset_s32`, `svld1uh_gather_u32base_index_s32`, `svld1uh_gather_u32base_offset_s32` ....
- Vector/predicate-facing data types include `svint32_t`, `svuint32_t`.
- Gather-specific coverage spans vector base held in `svuint32_t` lanes, signed 32-bit scalar-base offsets, unsigned 32-bit scalar-base offsets, signed 32-bit indices with element scaling, unsigned 32-bit indices with element scaling; the file checks both overloaded entry points and the explicit, type-qualified spellings.

## Control Flow
- Each comment block defines an expected assembly pattern for one wrapper function, and the following macro invocation emits the corresponding C test body for that case.
- The file exercises 27 gather wrappers: 5 tied-register cases, 5 untied-register cases, and 0 extension cases where `svextw_*` coerces 32-bit lanes to the form required by the addressing mode.
- Control-flow is flat: each wrapper performs exactly one load, but the suite varies whether the address comes from a vector base, scalar base plus vector offset, or scalar base plus scaled vector index to force specific `ld1h` encodings.

## Dependencies
- The file depends on `test_sve_acle.h` for the `TEST_*` macro definitions and the `check-function-bodies` harness contract used throughout this SVE ACLE assembly testsuite.
- It also depends on AArch64 SVE code generation being available, because the expected mnemonics are `ld1h`-family instructions over predicate register `p0` and Z registers.
- A `dg-skip-if` directive suppresses the file when `-DSTREAMING_COMPATIBLE` is active, indicating that these gather forms are not expected to match the same codegen constraints in streaming-compatible mode.
- No project-local runtime helpers are called directly in the source body; all behavior is expressed through ACLE intrinsic calls embedded in macro arguments.

## Integration Points
- The main integration point is GCC testsuite assembly verification: `dg-final { check-function-bodies ... }` matches each named wrapper against the regex in the preceding comment block.
- This file integrates overloaded intrinsics such as `svld1uh_gather_index_s32` with explicit forms in the same wrapper, confirming both front-end name resolution and back-end addressing-mode lowering.
- Because every wrapper name is unique and appears in the regex comments, failures localize cleanly to a single addressing form or constant-range boundary within this source file.

## Risks
- The primary risk is brittle assembly matching: harmless instruction-selection changes, register-allocation differences, or alternative but valid address materialization strategies can fail the regex even when semantics are unchanged.
- Gather cases are especially sensitive to signed/unsigned extension details (`sxtw`, `uxtw`, `lsl`) and to the immediate range allowed by `ld1h`. A backend change that alters when GCC inserts `mov`/`lsl` helpers would require synchronized regex updates.
- The file does not execute runtime assertions, so it cannot catch semantic mismatches that still happen to print the expected mnemonic pattern.

## Test/Build Signals
- Build gating is encoded entirely in DejaGNU directives at the top of the file: `/* { dg-skip-if "" { *-*-* } { "-DSTREAMING_COMPATIBLE" } { "" } } */`; `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" { target { ! ilp32 } } } } */`.
- A healthy compile should emit 27 named functions, from `ld1uh_gather_s32_tied1` through `ld1uh_gather_untied_s32_u32index`, each ending in a single `ld1h`-family load and `ret` according to the regex comments.
- Streaming-compatible builds are expected to skip the file rather than pass or fail it, which is itself a useful signal that the testsuite metadata is being honored.
