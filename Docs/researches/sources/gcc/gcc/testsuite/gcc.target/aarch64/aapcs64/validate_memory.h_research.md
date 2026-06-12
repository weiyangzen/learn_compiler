# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/aapcs64/validate_memory.h

## Purpose
This file is framework code for the AArch64 AAPCS64 tests. It does not stand alone as a user program; instead it supplies shared types, macros, validation logic, or assembly scaffolding that many ABI conformance tests expand through inclusion.

## Important APIs/Data Structures
Named functions visible in the file include validate_memory. Important declared types/data structures include size_t, enum structure_type, enum structure_type. Preprocessor hooks/macros used here include VALIDATE_MEMORY_H. `validate_memory` plus `enum structure_type` are the main runtime API, translating ABI-layout classes such as `flat`, `i32in128`, and `f32in64` into bytewise comparison rules.

## Control Flow
The only runtime path is `validate_memory`, which branches on the synthetic layout enum and performs byte-reversed chunk comparisons for big-endian homogeneous layouts before falling back to `memcmp`.

## Dependencies
All runnable AAPCS64 cases depend on the shared harness contract: `abitest-common.h` defines the saved-register offsets, `abitest.S` materializes the snapshot, and `validate_memory.h` performs byte-level comparison for tricky layouts.

## Integration Points
The source is tightly integrated with the AAPCS64 mini-framework: the test file is included as data by shared headers, expanded into call/check code, and in many cases paired with `abitest.S` so raw register/stack state can be inspected. This source carries little or no inline DejaGnu metadata, which suggests surrounding `.exp` logic or historical testsuite conventions provide the build context.

## Risks
The main risk is hidden coupling between the macro DSL, hard-coded register offsets, and the assembly harness. If one piece changes without the others, the test can fail in ways that look like ABI regressions but are really framework drift.

## Test/Build Signals
Inline test metadata is sparse here. The strongest build signal is simply whether the translation unit compiles, links, or behaves correctly inside the surrounding testsuite driver.
