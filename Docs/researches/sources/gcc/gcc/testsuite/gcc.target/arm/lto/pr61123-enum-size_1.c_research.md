# Research: sources/gcc/gcc/testsuite/gcc.target/arm/lto/pr61123-enum-size_1.c

## Purpose
This file acts as a targeted regression check for LTO pipeline.

## Important APIs/Data Structures
Defined functions/symbol entry points: foo2.

## Control Flow
The main code path is concentrated in `foo2`, with the test observing how GCC lowers or executes that routine under the selected Arm configuration.

## Dependencies
The test is sensitive to target configuration: LTO pipeline.

## Integration Points
Touches LTO object/link metadata handling instead of only per-translation-unit code generation.

## Risks
The file is intentionally narrow, so it validates a specific regression signature rather than providing broad functional coverage.

## Test/Build Signals
This file is a shared helper and does not carry its own dejagnu directives; signals come from the tests that include it.
