# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/compact_f64.c

## Purpose
This file validates lowering of `svcompact_f64` and overloaded `svcompact` calls on `svfloat64_t`. It is intentionally small: the point is to prove that the backend emits `compact` directly for both tied and untied destinations without introducing extra predication mistakes.

## Important APIs/Data Structures
The relevant API surface is `svcompact_f64(p0, vector)` plus the overloaded `svcompact(p0, vector)`. The data structure under test is a single `svfloat64_t` vector and its interaction with the predicate argument.

## Control Flow
There are exactly two tests. One keeps the destination tied to the source and should lower straight to `compact`, while the other uses an untied source register and still expects a direct `compact` with the correct source operand. Both are driven by comment-based regexes and `TEST_UNIFORM_Z` wrappers.

## Dependencies
In addition to `test_sve_acle.h` and `check-function-bodies`, this file carries `dg-skip-if` for `-DSTREAMING_COMPATIBLE`. That skip is part of the contract of the test: it should not run in the streaming-compatible configuration where this instruction form is not expected.

## Integration Points
The test hooks into GCC's ACLE builtin expansion for `svcompact`, the SVE `compact` instruction selector, and the testsuite's streaming-mode gating logic.

## Risks
The highest-value regression here is backend drift around streaming compatibility or operand tying. Because the file is so focused, any extra move or a change in instruction legality is easy to spot, but it also means the test is brittle if the intended ABI or streaming rules change.

## Test/Build Signals
The two explicit signals are the `dg-skip-if` guard against `-DSTREAMING_COMPATIBLE` and the `check-function-bodies` assembly match. There are no extra target flags and no runtime execution.

