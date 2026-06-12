# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mtp.c

## Purpose
This file acts as a targeted regression check.

## Important APIs/Data Structures
Defined functions/symbol entry points: foo.
Notable target-specific mechanisms: TLS variable.

## Control Flow
The main code path is concentrated in `foo`, with the test observing how GCC lowers or executes that routine under the selected Arm configuration.

## Dependencies
Dependencies are mostly implicit through GCC testsuite machinery and the target options selected by surrounding tests.

## Integration Points
Exercises thread-pointer access lowering and how the chosen `-mtp=` strategy maps onto target-specific special-register reads.

## Risks
The file is intentionally narrow, so it validates a specific regression signature rather than providing broad functional coverage.

## Test/Build Signals
This file is a shared helper and does not carry its own dejagnu directives; signals come from the tests that include it.
