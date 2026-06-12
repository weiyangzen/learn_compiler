# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/aapcs64/abitest-common.h

## Purpose
This file is framework code for the AArch64 AAPCS64 tests. It does not stand alone as a user program; instead it supplies shared types, macros, validation logic, or assembly scaffolding that many ABI conformance tests expand through inclusion.

## Important APIs/Data Structures
Named functions visible in the file include rt_endian_check. Important declared types/data structures include enum aapcs64_test_kind. Preprocessor hooks/macros used here include __AAPCS64_BIG_ENDIAN__, IN_FRAMEWORK, D0, D1, D2, D3, and 50 more. The file publishes the canonical offsets (`D0`, `S0`, `W0`, `X0`, `Q0`, `STACK`, etc.) and the `enum aapcs64_test_kind` values that synchronize C test code with the assembly harness.

## Control Flow
This support file does not define an independent test flow. Its effect appears when includers or the assembly harness expand it into type declarations, constants, or helper routines used by many ABI tests.

## Dependencies
All runnable AAPCS64 cases depend on the shared harness contract: `abitest-common.h` defines the saved-register offsets, `abitest.S` materializes the snapshot, and `validate_memory.h` performs byte-level comparison for tricky layouts.

## Integration Points
The source is tightly integrated with the AAPCS64 mini-framework: the test file is included as data by shared headers, expanded into call/check code, and in many cases paired with `abitest.S` so raw register/stack state can be inspected. This source carries little or no inline DejaGnu metadata, which suggests surrounding `.exp` logic or historical testsuite conventions provide the build context.

## Risks
The main risk is hidden coupling between the macro DSL, hard-coded register offsets, and the assembly harness. If one piece changes without the others, the test can fail in ways that look like ABI regressions but are really framework drift. Endian-sensitive offsets are another risk area because some expectations move within a saved register slot between little- and big-endian builds.

## Test/Build Signals
Inline test metadata is sparse here. The strongest build signal is simply whether the translation unit compiles, links, or behaves correctly inside the surrounding testsuite driver.
