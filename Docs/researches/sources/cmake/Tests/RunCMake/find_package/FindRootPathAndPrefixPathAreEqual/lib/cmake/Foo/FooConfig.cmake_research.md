# Research: sources/cmake/Tests/RunCMake/find_package/FindRootPathAndPrefixPathAreEqual/lib/cmake/Foo/FooConfig.cmake

## Purpose
Deliberately minimal config-mode package entry point. The file exists mainly to confirm that CMake discovered the expected location; the surrounding test logic checks path selection, policy scoping, or transitive load behavior.

## Important APIs/Data Structures
No rich API surface is implemented here; the file acts as a marker that package discovery reached the expected location.

## Control Flow
There is effectively no internal flow. Successful execution is itself the signal that CMake located this file and accepted an empty script as the package entry point.

## Dependencies
Key dependencies are the surrounding RunCMake harness plus CMake's `find_package` implementation.

## Integration Points
## Integration points
it integrates transitively through local fixture discovery rather than direct user-facing APIs.

## Risks
## Risks
the file is a narrow fixture, so its main risk is silent drift between the intended edge case and the behavior actually asserted by the surrounding test.

## Test/Build Signals
Its signal comes from transitive execution inside the local RunCMake `find_package` test subset.
