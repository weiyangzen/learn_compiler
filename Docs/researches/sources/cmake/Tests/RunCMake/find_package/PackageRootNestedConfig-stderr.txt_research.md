# Research: sources/cmake/Tests/RunCMake/find_package/PackageRootNestedConfig-stderr.txt

## Purpose
Expected stderr oracle for `PackageRootNestedConfig`. The file constrains warnings, fatal diagnostics, or debug-find traces that should appear when the paired scenario runs.

## Important APIs/Data Structures
The important data structure is the ordered line stream or regex body consumed by RunCMake. Key lines include `----------`; `Foo_ROOT      :`; `ENV{Foo_ROOT} :`; `Bar_DIR       :`.

## Control Flow
There is no executable control flow in this file. RunCMake loads it after the scenario finishes and compares the produced stream or configure-log output against this oracle.

## Dependencies
Key dependencies are the sibling `PackageRoot` module/config fixtures and the `CMP0074` package-root policy; nearby fixture files `PackageRootNestedConfig.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `PackageRootNestedConfig` scenario; the RunCMake comparison step consumes this file after the paired scenario finishes; the closest same-family or same-directory fixtures are `PackageRootNestedConfig.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`.

## Risks
## Risks
message wording, path normalization, or debug-find ordering changes can make the oracle brittle across CMake revisions and platforms; path-resolution tests are sensitive to host path normalization, separator rules, symlink handling, and environment leakage.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `PackageRootNestedConfig` directly in the `find_package` suite.
