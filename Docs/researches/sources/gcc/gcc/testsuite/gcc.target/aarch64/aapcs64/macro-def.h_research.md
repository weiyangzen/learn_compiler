# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/aapcs64/macro-def.h

## Purpose
This file is framework code for the AArch64 AAPCS64 tests. It does not stand alone as a user program; instead it supplies shared types, macros, validation logic, or assembly scaffolding that many ABI conformance tests expand through inclusion.

## Important APIs/Data Structures
Preprocessor hooks/macros used here include LAST_ARG_NONFLAT, LAST_ARG, ARG_NONFLAT, ARG, ANON, LAST_ANON, and 70 more. The core interface is macro-based rather than function-based: each mode macro rewires `ARG`-family forms into a different generated artifact, making this header the DSL for the ABI tests.

## Control Flow
Control flow here is preprocessor control flow. Different mode macros redefine `ARG`, `LAST_ARG`, `ANON`, and related helpers so the same test file can expand into prototypes, calls, stack validations, or `va_arg` assignments.

## Dependencies
All runnable AAPCS64 cases depend on the shared harness contract: `abitest-common.h` defines the saved-register offsets, `abitest.S` materializes the snapshot, and `validate_memory.h` performs byte-level comparison for tricky layouts.

## Integration Points
The source is tightly integrated with the AAPCS64 mini-framework: the test file is included as data by shared headers, expanded into call/check code, and in many cases paired with `abitest.S` so raw register/stack state can be inspected. This source carries little or no inline DejaGnu metadata, which suggests surrounding `.exp` logic or historical testsuite conventions provide the build context.

## Risks
The main risk is hidden coupling between the macro DSL, hard-coded register offsets, and the assembly harness. If one piece changes without the others, the test can fail in ways that look like ABI regressions but are really framework drift.

## Test/Build Signals
Inline test metadata is sparse here. The strongest build signal is simply whether the translation unit compiles, links, or behaves correctly inside the surrounding testsuite driver.
