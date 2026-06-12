# Research: sources/cmake/Tests/RunCMake/FindPython/android_root/include/python3.13/Python.h

## Purpose
This header is a fixture input used to satisfy discovery logic during module tests. It carries just enough version or API surface for CMake to identify the dependency and to distinguish one simulated installation from another.

## Important APIs/Data Structures
The header is mostly a discovery/version fixture, so the key data it exposes is its path, guard structure, and version-identifying tokens.

## Control Flow
Control flow is not meaningful here; the file acts as static fixture data.

## Dependencies
The file depends on `its enclosing CMake test and compiler toolchain`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with `FindPython*` component, ABI, virtualenv, and cross-compiling tests; peer fixtures such as `Android.cmake`, `ArtifactsInteractive.cmake`, `ArtifactsPrefix.cmake`, `CrossCompiling-BOTH.cmake`.

## Risks
Key risks: headers used only for detection can silently stop matching if version macros or include paths change.

## Test/Build Signals
Test and build signals: presence at the expected include path is itself a detection signal.
