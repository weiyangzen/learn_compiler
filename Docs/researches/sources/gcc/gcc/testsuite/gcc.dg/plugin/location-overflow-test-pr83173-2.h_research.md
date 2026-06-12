# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/location-overflow-test-pr83173-2.h

## Purpose
This second PR83173 helper header provides another once-only include target in the overflowed line-map scenario. It complements `-1.h` by participating in the same `#pragma once` include graph.

## Important APIs/Data Structures
Like the first header, it consists of `#pragma once` and a unique macro definition `LOCATION_OVERFLOW_TEST_PR83173_2_H`. The filename identity is the important test artifact.

## Control Flow
It is included from `location-overflow-test-pr83173.h` after `-1.h`. Its inclusion helps ensure the preprocessor handles large locations and once-only headers without emitting stray repeated file markers.

## Dependencies
It depends on the parent header and the plugin-enabled top-level preprocessing run. There are no executable semantics.

## Integration Points
The file participates in the generated line-marker stream for `location-overflow-test-pr83173.i`. It is structural test data for the preprocessor subsystem.

## Risks
Whitespace or directive changes can alter the exact preprocessed output and invalidate the top-level scan rules. Since it is effectively metadata for the regression, accidental refactoring would be risky.

## Test/Build Signals
Indirect only: correct behavior is inferred from the parent test’s scans over the preprocessed file. The header has no direct assertions.

