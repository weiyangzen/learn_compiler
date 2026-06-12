# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1sh_gather_s64.c

## Purpose
This file is a GCC AArch64 SVE2 ACLE assembly test for the `ldnt1sh_gather_s64` intrinsic family. It verifies that gather non-temporal loads are lowered to the expected `ldnt1*` instruction form for the file's result/base types, including tied, untied, scalar-offset, and vector-offset/index entry points.

## Important APIs/Data Structures
- Harness macros used: `TEST_LOAD_GATHER_ZS`, `TEST_LOAD_GATHER_SZ`.
- ACLE entry points visible in this file include `svint64_t`, `svuint64_t`, `svldnt1sh_gather_u64base_s64`, `svldnt1sh_gather_s64`, `svldnt1sh_gather_u64base_offset_s64`, `svldnt1sh_gather_offset_s64`, `svldnt1sh_gather_u64base_index_s64`, `svldnt1sh_gather_index_s64`, `svldnt1sh_gather_s64offset_s64`, `svldnt1sh_gather_u64offset_s64`, `svldnt1sh_gather_s64index_s64`, `svldnt1sh_gather_u64index_s64`.
- Data types exercised: `svint64_t`, `svuint64_t`, `int16_t`.

## Control Flow
- The file is declarative: each block comment defines the expected assembly regex for one generated function, and the following harness macro instantiates a typed and overloaded intrinsic call pair to compare against that expectation.
- Coverage proceeds by addressing mode rather than by runtime branching: base-vector forms come first, then scalar byte offsets or scaled indices, followed by vector offset/index overloads when the element width permits them.
- Immediate coverage in this file includes `-2`, `0`, `5`, `6`, `62`, `64`, `-1`, `31`, `32`, which is used to probe zero, negative, and boundary-scaled encodings.
- Named cases in source order: `ldnt1sh_gather_s64_tied1`, `ldnt1sh_gather_s64_untied`, `ldnt1sh_gather_x0_s64_offset`, `ldnt1sh_gather_m2_s64_offset`, `ldnt1sh_gather_0_s64_offset`, `ldnt1sh_gather_5_s64_offset`, `ldnt1sh_gather_6_s64_offset`, `ldnt1sh_gather_62_s64_offset`, `ldnt1sh_gather_64_s64_offset`, `ldnt1sh_gather_x0_s64_index`, and 17 more.

## Dependencies
- `test_sve_acle.h` supplies the harness macros used to materialize each test function.
- DejaGnu directives in the file control feature gating, skip behavior, and assembly-body verification.
- `STREAMING_COMPATIBLE` conditionals alter coverage in streaming mode, either by skipping the file or by adding `+sme2` when streaming-compatible encodings are intended to work.

## Integration Points
- The file integrates with GCC's AArch64 ACLE lowering path by comparing typed intrinsics with overloaded aliases inside the same harness macro.
- It also integrates with instruction-selection rules for base-plus-vector, scalar offset, scaled index, and vector offset/index addressing forms.

## Risks
- Addressing-scale mistakes are the main regression risk: byte, halfword, and word gathers encode different offset/index scaling rules, and these files deliberately probe boundary immediates where codegen often drifts.
- The tests are assembly-shape only, so they would not detect a semantic mismatch if the compiler emitted a different but regex-compatible address computation.

## Test/Build Signals
- DejaGnu directives present: `{ dg-skip-if "" { *-*-* } { "-DSTREAMING_COMPATIBLE" } { "" } }`; `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" { target { ! ilp32 } } } }`.
- Assembly matching is centered on these mnemonics: `ldnt1sh` x27, `mov` x9, `add` x6, `lsl` x1.
- Test-case count: 27 macro-expanded functions.
- The file relies on `check-function-bodies` regexes to distinguish plain base forms from scalar-offset, scaled-index, and vector-offset/index forms.
