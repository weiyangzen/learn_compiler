# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/cnt_s64.c

## Purpose
This file checks that the signed count intrinsics `svcnt_s64_*` and their overloaded `svcnt_*` aliases lower to the SVE `cnt` instruction for `.d` lanes. It focuses on masked merge, zeroing, and `x` forms, while preserving the distinction between a signed source vector (`svint64_t`) and the unsigned count result (`svuint64_t`).

## Important APIs/Data Structures
The tests are built around `svint64_t` input vectors, `svuint64_t` results, and the `TEST_DUAL_Z` macro family. Each function compares a typed ACLE spelling against the overloaded form so the file exercises both name resolution paths and the expected lane suffix in assembly comments.

## Control Flow
The file is a flat sequence of standalone test functions. Each block starts with a regex-style assembly expectation in a comment and then defines a function that calls the typed intrinsic and its overloaded twin. The cases cover a tied merge destination, an untied merge destination that needs `movprfx`, a zeroing form, and an `x` form.

## Dependencies
The source includes `test_sve_acle.h` and relies on the DejaGnu `check-function-bodies` directive at file scope. It does not add extra target flags, so it assumes the surrounding SVE ACLE test harness is already selecting an AArch64 SVE-capable configuration.

## Integration Points
This file plugs directly into GCC's AArch64 SVE ACLE lowering path. It touches overload resolution, register tying decisions, `movprfx` insertion, and final instruction selection for the `cnt` lane width used by the chosen vector element type.

## Risks
The main risk is silent drift in alias handling: the typed intrinsic and overloaded form might still compile but stop producing equivalent code. Another risk is incorrect `movprfx` placement when destination and source alias differently, especially because the test expects exact tied-versus-untied behavior rather than just functional equivalence.

## Test/Build Signals
The only explicit test signal is `dg-final { check-function-bodies ... }`, so the reportable outcome is whether the final assembly body matches the comment regex. There are no runtime checks or extra build options in this file.

