# Research: sources/cmake/Tests/RunCMake/XcFramework/RunCMakeTest.cmake

## Purpose
Master orchestration script for XCFramework creation, consumption, export, and import tests across Apple platforms and generator variants.

## Important APIs/Data Structures
Defines helper functions `create_library`, `create_libraries`, `create_xcframework`, `create_executable`, and `create_executables`; uses `run_cmake_with_options`, `run_cmake_command`, `run_cmake`, `file(REAL_PATH)`, conditional logic on `RunCMake_GENERATOR`, `RunCMake_GENERATOR_IS_MULTI_CONFIG`, and `CMake_TEST_XCODE_VERSION`. Key data includes platform lists, architecture lists, sysroots, install prefixes, and XCFramework paths.

## Control Flow
The script first determines platform coverage and architecture tuples, then builds per-platform libraries/frameworks, creates XCFramework bundles with `xcodebuild -create-xcframework`, tests consumer executables against those bundles, verifies incomplete bundle diagnostics, exports install/build-tree package configs, and finally re-imports those exported packages through `find_package`-style scenarios.

## Dependencies
Depends on Xcode/Apple SDK tooling, `xcodebuild`, generator capabilities, the sample source trees under `mylib`, `myexe`, and `myconsuminglib`, plus CMake package-config helper APIs.

## Integration Points
This file is the hub for every wrapper scenario and expected-output fixture in the `XcFramework` directory. Nearly all leaf files exist to feed one branch of this orchestration.

## Risks
This is the most integration-heavy script in the group. It is sensitive to Xcode version checks, SDK naming, symlink behavior, multi-config layout, and Apple-platform availability such as visionOS gating.

## Test/Build Signals
Success means a long chain of configure/build/install/import steps completed across multiple platforms. Failure signals include explicit incomplete-XCFramework diagnostics and mismatches in imported target file locations echoed by the sample consumers.
