# Research: sources/cmake/Modules/Compiler/Clang-CXX-TestableFeatures.cmake

## Purpose
Enumerates the Clang C++ feature names that can be tested with `__has_feature()` and maps them to CMake’s internal `_cmake_feature_test_*` variables.

## Important APIs/Data Structures
Important data are the `testable_features` list and the derived `_cmake_feature_test_<feature>` assignments, plus a handful of manually mapped feature aliases for cases where CMake’s feature name and Clang’s `__has_feature()` name differ.

## Control Flow
The module starts from a curated list of CMake feature identifiers, generates default `__has_feature()` predicates for each one, and then overrides special cases such as aggregate NSDMI or override-control features with custom expressions.

## Dependencies
It depends on a caller defining `_cmake_oldestSupported` before inclusion and on Clang supporting the `__has_feature` builtin used by the generated expressions.

## Integration Points
This file is included by Clang and AppleClang C++ feature-test modules to avoid duplicating the shared mapping table.

## Risks
Feature-name aliasing is subtle here; if a manual override is wrong or omitted, CMake can misclassify a supported or unsupported C++ language feature.

## Test/Build Signals
The output is purely data-driven: later compiler-feature recording succeeds only if these generated expressions align with real Clang behavior.
