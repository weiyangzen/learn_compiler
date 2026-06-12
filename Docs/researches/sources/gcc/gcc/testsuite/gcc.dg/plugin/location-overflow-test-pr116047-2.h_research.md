# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/location-overflow-test-pr116047-2.h

## Purpose
This companion header for PR 116047 exists mainly as an include-depth perturbation. It helps the testsuite verify that nested includes under large source-location offsets do not corrupt the line map used by the enclosing header.

## Important APIs/Data Structures
There is no executable code or data structure content in this header; its significance is structural. Its presence affects the include stack and therefore the line-map state observed by `__LINE__` in the including header.

## Control Flow
The header is included by `location-overflow-test-pr116047-1.h`, after which control returns to the including header’s `static_assert`. Its role is to add one include transition without introducing extra semantic content.

## Dependencies
It depends entirely on the surrounding test driver and the overflow plugin. There are no direct library or compiler-API dependencies beyond standard preprocessing.

## Integration Points
This file integrates only as part of the include graph for `location-overflow-test-pr116047.c`. It is not meaningful in isolation, but it is necessary to reproduce the line-map scenario the top-level test is checking.

## Risks
Any edits that add lines or tokens here can change the downstream `__LINE__` value in the including header and break the regression. Because its role is structural, accidental “cleanup” would be risky.

## Test/Build Signals
The file has no standalone signal. Its success is inferred from the top-level test’s `static_assert` and `scan-file` checks on the preprocessed output.

