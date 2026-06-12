# Research: sources/cmake/Tests/RunCMake/XcFramework/import-genex-common.cmake

## Purpose
Variant of the shared import scenario that prints the resolved path of `mylib-genex`, the target whose XCFramework location is expressed through generator expressions.

## Important APIs/Data Structures
Uses `find_package(mylib REQUIRED)` and a `print_loc` custom target echoing `$<TARGET_FILE:mylib-genex>`.

## Control Flow
Resolves the exported package config and emits the chosen generated-expression-backed target file path during the build step.

## Dependencies
Depends on the `mylib-genex` export written by `export-common.cmake`.

## Integration Points
Included by `import-macos-*-specific-genex.cmake` wrappers and validated through stdout fixtures.

## Risks
This specifically protects generator-expression export/import behavior, which can regress independently of the plain `mylib` path.

## Test/Build Signals
Build stdout should include `mylib-genex location: ...` with the chosen platform-specific artifact path.
