# Research: sources/cmake/Tests/RunCMake/Framework/FrameworkSystemIncludeTest.c

## Purpose
This native source file is a small compile or runtime fixture used by the CMake tests. It provides a concrete translation unit so the surrounding test can validate include paths, link settings, framework layout, or language/module discovery.

## Important APIs/Data Structures
Functions exported or defined here include `foo`. Included headers reveal the external API surface: `Example/Example.h`.

## Control Flow
The control flow is straightforward native code centered on `foo`.

## Dependencies
The file depends on `Example/Example.h`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with framework layout and consumption tests on Apple-style bundle structures; peer fixtures such as `FrameworkSystemIncludeTest.cmake`, `RunCMakeTest.cmake`.

## Risks
Key risks: its main risk is drifting away from the build assumptions encoded by the surrounding CMake test.

## Test/Build Signals
Test and build signals: must compile successfully within its owning scenario.
