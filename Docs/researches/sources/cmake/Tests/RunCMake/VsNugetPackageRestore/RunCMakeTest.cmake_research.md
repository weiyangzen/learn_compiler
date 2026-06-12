# Research: sources/cmake/Tests/RunCMake/VsNugetPackageRestore/RunCMakeTest.cmake

## Purpose
Top-level driver for the NuGet package restore test matrix. It configures the consumer project once and then exercises several `cmake --build --resolve-package-references=...` modes.

## Important APIs/Data Structures
Uses `include(RunCMake)`, sets `RunCMake_TEST_BINARY_DIR`, calls `run_cmake`, toggles `RunCMake_TEST_NO_CLEAN`, and dispatches builds with `run_cmake_command`. Important data is the named result channel for `off`, `only`, `on`, and invalid `wrong` restore modes.

## Control Flow
The script first configures `VsNugetPackageRestore`, then reuses the same binary tree to run four build commands that differ only in the `--resolve-package-references` setting.

## Dependencies
Depends on the shared `RunCMake` module, the sibling scenario file, and a generator that supports the Visual Studio restore switch being tested.

## Integration Points
The named command invocations map directly to the checked-in expected result and stderr fixtures such as `vs-nuget-package-restore-off-stderr.txt`.

## Risks
The test is generator- and CLI-option-specific. Any upstream wording change in CMake CLI errors or Visual Studio restore behavior can invalidate the expected fixtures.

## Test/Build Signals
Signal files in this directory show the expected outcomes: `off` and `wrong` are expected failure-style fixtures, while `only` and `on` are driven through the harness without local per-file expectation files in this group.
