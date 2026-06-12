# Research: sources/cmake/Modules/Dart.cmake

## Purpose
`Dart.cmake` is a deprecated compatibility layer that preserves legacy `include(Dart)` behavior while steering projects toward `CTest`. It conditionally enables testing, exposes historic dashboard-related options, and wires old Dart/CTest target setup when policy `CMP0145` allows it.

## Important APIs/Data Structures
The module defines the cache option `BUILD_TESTING` and, when enabled, legacy cache variables such as `DART_VERBOSE_BUILD`, `DART_BUILD_ERROR_REPORT_LIMIT`, `DART_BUILD_WARNING_REPORT_LIMIT`, and `DELIVER_CONTINUOUS_EMAIL`. It toggles sentinel variables `RUN_FROM_DART` and `RUN_FROM_CTEST_OR_DART` around `include(CTest)` and `include(CTestTargets)` to alter included-module behavior.

## Control Flow
The file first re-checks `CMP0145` and emits a warning if the policy is unset. It always creates `BUILD_TESTING`. If testing is enabled, it temporarily forces `CMP0145` to `OLD`, runs `find_package(Dart QUIET)`, then performs legacy setup: include `CTest`, locate compression/java utilities, declare dashboard-related options, detect an old Dart client tree via `DART_ROOT`, optionally locate `Tclsh`, create dashboard directories, configure `DartConfiguration.tcl`, and define the experimental dashboard naming convention. It finishes by including `CTestTargets`.

## Dependencies
Direct dependencies are `CTest`, `CTestTargets`, `find_package(Dart)`, and optionally `find_package(Tclsh)`. Runtime behavior also depends on external tools such as `gzip`, `gunzip`, and `java` when legacy dashboard submission is in use.

## Integration Points
Projects that still call `include(Dart)` at top level receive `BUILD_TESTING` and the same test-target surface they would historically expect. The module effectively forwards most modern behavior to `CTest` while retaining the old variable names and configuration files.

## Risks
The file is policy-gated and deprecated, so projects depending on it are carrying compatibility debt. It also mixes modern CTest setup with obsolete Dart client assumptions, including filesystem probes under `DART_ROOT`. Because much of the logic is conditional on legacy tools being present, behavior can vary sharply between environments.

## Test/Build Signals
Configuration should expose `BUILD_TESTING` and, when enabled, produce `CTest` targets plus optional `DartConfiguration.tcl` in the build tree if an old Dart client layout exists. Policy warnings around `CMP0145` are explicit signals that the compatibility path is in effect.
