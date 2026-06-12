# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/location-overflow-test-pr116047.c

## Purpose
This preprocessing-only driver exercises PR preprocessor/116047 with the location overflow plugin active. It verifies that `__LINE__` remains correct in nested headers even when the initial source location is forced near the overflow boundary.

## Important APIs/Data Structures
The main elements are the `-nostdinc -std=c23` compile mode, the plugin argument `0x4ffe0180`, and the include of `location-overflow-test-pr116047-1.h`. The observable API is the emitted preprocessed file `location-overflow-test-pr116047.i` checked by `scan-file`.

## Control Flow
The translation unit simply includes the first helper header. That header includes the second helper and then performs the line-sensitive `static_assert`. The final directive scans the preprocessed output to ensure the assertion text contains `6 == 6`.

## Dependencies
It depends on both helper headers and on `location_overflow_plugin.cc`. C23 support is required for `static_assert` in the source form used here.

## Integration Points
This file ties together the plugin and helper headers into a DejaGnu preprocessing test. It is the top-level artifact that turns the header-only line-map scenario into a stable oracle.

## Risks
The exact plugin argument is part of the reproduction; changing it can move the line-map state away from the bug boundary. The test is also line-number fragile by design.

## Test/Build Signals
Success is preprocessing completion and a `scan-file` match proving the generated `.i` file contains the expected `static_assert` line relationship. No runtime behavior is involved.

