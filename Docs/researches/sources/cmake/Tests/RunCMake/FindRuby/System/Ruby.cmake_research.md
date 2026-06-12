# Research: sources/cmake/Tests/RunCMake/FindRuby/System/Ruby.cmake

## Purpose
This CMake script encodes a focused RunCMake test case for `System`. It sets up module inputs, calls discovery or build commands, and asserts behavior through fatal errors, target checks, or emitted status output.

## Important APIs/Data Structures
Targets or imported targets mentioned: `ruby_version_var`, `ruby_version_tgt`. Important CMake commands: `enable_language`, `cmake_policy`, `find_package`, `if`, `message`, `foreach`, `add_executable`, `add_test`.

## Control Flow
The script is procedural CMake: it sets variables, then performs package discovery, target or test creation, iteration over variants or cases, conditional branching. Validation failures are surfaced directly through fatal or non-fatal diagnostic messages rather than deferred assertions.

## Dependencies
The file depends on `Ruby 1.9.9 REQUIRED`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with the generic `RunCMake` test driver; peer fixtures such as `RunCMakeTest.cmake`, `FrameworkSystemIncludeTest.cmake`, `RunCMakeTest.cmake`, `NoSystem-stderr.txt`.

## Risks
Key risks: behavior is sensitive to cache, environment, or generator state; version and policy assertions can become stale when upstream CMake behavior changes; small diagnostic text changes can break golden-output expectations.

## Test/Build Signals
Test and build signals: defines ctest-visible test cases; primary signal is whether package discovery succeeds and which variables/targets are set.
