# Research: sources/cmake/Source/kwsys/testFail.c

## Purpose
`testFail.c` is an intentionally failing test binary used to verify dashboard or CTest behavior around expected failures.

## Important APIs/Data Structures
It uses `getenv`, `strcmp`, and `printf`, keyed on the `DASHBOARD_TEST_FROM_CTEST` environment variable.

## Control Flow
`testFail` reads the environment variable, prints its value if present, prints a message that the test intentionally fails, and then either returns `0` for older CTest compatibility when the variable equals `"1"` or returns `argc` to force a non-zero exit.

## Dependencies
The file depends only on standard C library headers.

## Integration Points
Its integration point is the test harness rather than kwsys runtime code. The source is designed to be launched by CTest/dashboard infrastructure to validate failure accounting.

## Risks
The behavior intentionally depends on external environment setup. If the harness stops setting `DASHBOARD_TEST_FROM_CTEST`, the compatibility branch for old CTest versions is bypassed.

## Test/Build Signals
The output text is part of the signal, but the main signal is the exit code: usually non-zero, except for the compatibility escape hatch when older CTest behavior is being simulated.
