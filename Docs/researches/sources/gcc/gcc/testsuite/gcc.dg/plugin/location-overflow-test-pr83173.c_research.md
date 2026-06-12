# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/location-overflow-test-pr83173.c

## Purpose
This preprocessing test targets PR83173. It checks that, under large source-location offsets, the preprocessor emits the entering line marker for a once-only header exactly once and does not later mention that same header spuriously.

## Important APIs/Data Structures
The driver sets the plugin argument `0x60000001`, includes `location-overflow-test-pr83173.h`, and defines a trivial `main`. The actual oracles are `scan-file` and `scan-file-not` directives over `location-overflow-test-pr83173.i`.

## Control Flow
During preprocessing, the source includes the wrapper header, which in turn includes the two once-only headers. After that, `main` is emitted. The testsuite then scans the preprocessed output for exactly one `# 1 "...location-overflow-test-pr83173-1.h" 1` marker and no other markers referencing that file.

## Dependencies
It depends on the wrapper/header trio and `location_overflow_plugin.cc`. The plugin forces the location regime under which the original preprocessor bug manifested.

## Integration Points
This file ties together the helper headers and output scans into a reproducible DejaGnu test. It lives alongside the other location overflow regressions but focuses specifically on line-marker duplication.

## Risks
Because the test matches raw preprocessor output, it is sensitive to path formatting and line-marker policy changes. The comments even include the exact marker pattern expected, underscoring that this is output-contract testing.

## Test/Build Signals
Success is a preprocessed file with one and only one relevant line marker for `-1.h`. There is no runtime component, and the compile phase is limited to preprocessing.

