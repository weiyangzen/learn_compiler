# Research: sources/cmake/Tests/RunCMake/find_dependency/bad-version-fuzzy-stderr.txt

## Purpose
This golden stderr file captures the expected diagnostic stream for the `bad-version-fuzzy` scenario. It locks down failure or warning wording that the harness compares against actual output.

## Important APIs/Data Structures
Important structures are textual assertions rather than callable APIs. Representative lines include: `CMake Error at .*/Modules/CMakeFindDependencyMacro\.cmake:[0-9]+ \(find_package\):; Could not find a configuration file for package "Pack1" that is compatible; with requested version "1\.4"\.; The following configuration files were considered but not accepted:`.

## Control Flow
The file itself does not execute logic. Its effective flow is upstream: a failing or warning path emits diagnostics, and the harness compares actual stderr to this stored expectation.

## Dependencies
Its primary dependency is the paired RunCMake scenario and the harness that compares expected versus actual output.

## Integration Points
It integrates as a golden artifact for the `bad-version-fuzzy` scenario and is consumed by the RunCMake harness rather than executed directly.

## Risks
Golden artifacts are brittle when diagnostics, logging format, or toolchain wording changes.

## Test/Build Signals
Representative expected lines: `CMake Error at .*/Modules/CMakeFindDependencyMacro\.cmake:[0-9]+ \(find_package\):; Could not find a configuration file for package "Pack1" that is compatible; with requested version "1\.4"\.`. File snapshot: CMake Error at .*/Modules/CMakeFindDependencyMacro\.cmake:[0-9]+ \(find_package\): Could not find a configuration file for package "Pack1" that is compatible with requested version "1\.4"\. The following configuration files were considered but not accepted:
