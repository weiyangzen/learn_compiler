# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/match_u16.c

## Purpose
This file verifies that the typed and overloaded `svmatch` intrinsics for `match_u16` produce the expected predicate compare instruction without unwanted register motion.

## Important APIs/Data Structures
- Harness macros used: `TEST_COMPARE_Z`.
- ACLE entry points visible in this file include `svuint16_t`, `svmatch_u16`, `svmatch`.
- Data types exercised: `svuint16_t`.

## Control Flow
- The file is declarative: each block comment defines the expected assembly regex for one generated function, and the following harness macro instantiates a typed and overloaded intrinsic call pair to compare against that expectation.
- Only two cases are needed: one where the destination predicate is also the governing predicate, and one where a different source predicate forces an untied form.
- Named cases in source order: `match_u16_tied`, `match_u16_untied`.

## Dependencies
- `test_sve_acle.h` supplies the harness macros used to materialize each test function.
- DejaGnu directives in the file control feature gating, skip behavior, and assembly-body verification.
- `STREAMING_COMPATIBLE` conditionals alter coverage in streaming mode, either by skipping the file or by adding `+sme2` when streaming-compatible encodings are intended to work.

## Integration Points
- The file integrates with GCC's AArch64 ACLE lowering path by comparing typed intrinsics with overloaded aliases inside the same harness macro.
- It checks that predicate policy and destination tie-offs map to the exact mnemonic without extra data-movement noise.

## Risks
- Predicate-source selection is the main risk because tied and untied cases differ only in which predicate register feeds the `match` instruction.

## Test/Build Signals
- DejaGnu directives present: `{ dg-skip-if "" { *-*-* } { "-DSTREAMING_COMPATIBLE" } { "" } }`; `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.
- Assembly matching is centered on these mnemonics: `match` x2.
- Test-case count: 2 macro-expanded functions.
