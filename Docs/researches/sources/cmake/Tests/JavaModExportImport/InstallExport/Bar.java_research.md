# Research: sources/cmake/Tests/JavaModExportImport/InstallExport/Bar.java

File profile: Java source fixture; 13 lines / 128 characters.
Suite context: `JavaModExportImport`. Java module export/import package generation coverage.

## Purpose
This source supports the `JavaModExportImport` fixture by defining symbols such as `Bar, printName, println`. The implementation is intentionally small so the test isolates build-graph or toolchain behavior instead of business logic.

## Important APIs/Data Structures
Packages/imports: `com.bar` Declared classes: `Bar` Methods in play: `Bar, printName, println`

## Control Flow
Execution is lightweight and purpose-built for the surrounding test: the file exposes only the minimal control flow needed to compile, link, parse, or validate a specific behavior.

## Dependencies
Dependencies are declared through package/import statements `com.bar` and through the Java targets built by the enclosing CMake scripts.

## Integration Points
`sources/cmake/Tests/JavaModExportImport/InstallExport/Bar.java` integrates as a fixture source within the `JavaModExportImport` test tree, giving the surrounding `CMakeLists.txt` files concrete compilation, linkage, or runtime inputs.

## Risks
Module-path rules are stricter than classpath rules, so small metadata changes can invalidate the import scenario.

## Test/Build Signals
Build/test signals are small and concrete: the file acts as a compile/link fixture for the enclosing test.
