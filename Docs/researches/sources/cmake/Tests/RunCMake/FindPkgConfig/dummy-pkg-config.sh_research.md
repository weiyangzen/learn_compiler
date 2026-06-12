# Research: sources/cmake/Tests/RunCMake/FindPkgConfig/dummy-pkg-config.sh

## Purpose
This shell script is a controlled test double that stands in for an external tool. It makes module behavior deterministic by returning predictable outputs based on the arguments and environment passed by the CMake test.

## Important APIs/Data Structures
The script interface is its accepted command-line switches and environment variables. In practice the important API surface is `--version`, `--exists`, `--static`, `--print-errors`, and `PKG_CONFIG_PATH`.

## Control Flow
The script loops over command-line arguments, dispatches on known flags with a `case` statement, and exits with codes chosen to let the CMake-side test distinguish success, mismatch, and unsupported paths.

## Dependencies
The file depends on `POSIX shell`, `environment variables`, `command-line arguments`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with `FindPkgConfig` environment, imported-target, and variable-query tests; peer fixtures such as `FindPkgConfig_CMAKE_APPBUNDLE_PATH.cmake`, `FindPkgConfig_CMAKE_FRAMEWORK_PATH.cmake`, `FindPkgConfig_CMP0126_NEW.cmake`, `FindPkgConfig_GET_MATCHING_ARGN.cmake`.

## Risks
Key risks: the script intentionally diverges from real tool behavior, so tests only cover the mocked contract.

## Test/Build Signals
Test and build signals: exit code and echoed text are the asserted outputs.
