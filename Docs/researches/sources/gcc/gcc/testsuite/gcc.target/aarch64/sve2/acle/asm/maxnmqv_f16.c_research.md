# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/maxnmqv_f16.c

## Purpose
This file tests SVE2.1 quadword-style reduction lowering for `maxnmqv_f16`. It ensures the frontend intrinsic selects the correct `*qv` reduction mnemonic and returns the fixed-width vector destination expected by the ACLE interface.

## Important APIs/Data Structures
- Harness macros used: `TEST_REDUCTION_D`.
- ACLE entry points visible in this file include `svfloat16_t`, `svmaxnmqv_f16`, `svmaxnmqv`.
- Data types exercised: `float16x8_t`, `svfloat16_t`.

## Control Flow
- The file is declarative: each block comment defines the expected assembly regex for one generated function, and the following harness macro instantiates a typed and overloaded intrinsic call pair to compare against that expectation.
- Control flow is minimal: the file emits one tied and one untied reduction function so the backend must prove that only the source vector changes while the destination stays in `v0`.
- Named cases in source order: `maxnmqv_d0_f16_tied`, `maxnmqv_d0_f16_untied`.

## Dependencies
- `test_sve_acle.h` supplies the harness macros used to materialize each test function.
- DejaGnu directives in the file control feature gating, skip behavior, and assembly-body verification.
- Local `#pragma GCC target` settings enable the architectural extension required by the intrinsic family.
- `STREAMING_COMPATIBLE` conditionals alter coverage in streaming mode, either by skipping the file or by adding `+sme2` when streaming-compatible encodings are intended to work.

## Integration Points
- The file integrates with GCC's AArch64 ACLE lowering path by comparing typed intrinsics with overloaded aliases inside the same harness macro.
- It validates the bridge from SVE vectors to fixed-width AdvSIMD-style destination tuples such as `v0.4s` or `v0.16b`.

## Risks
- Support depends on `+sve2p1`; a backend that accepts the intrinsic but lowers to the wrong reduction mnemonic would fail this file.
- Only tied and untied source-register cases are checked, so broader scheduling or ABI issues remain outside this file's scope.

## Test/Build Signals
- DejaGnu directives present: `{ dg-do assemble { target aarch64_asm_sve2p1_ok } }`; `{ dg-do compile { target { ! aarch64_asm_sve2p1_ok } } }`; `{ dg-skip-if "" { *-*-* } { "-DSTREAMING_COMPATIBLE" } { "" } }`; `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.
- Target pragmas present: `+sve2p1`.
- Assembly matching is centered on these mnemonics: `fmaxnmqv` x2.
- Test-case count: 2 macro-expanded functions.
- `dg-do assemble` plus `dg-do compile` split the coverage so unsupported assemblers still parse the source while capable targets must accept the final mnemonic.
