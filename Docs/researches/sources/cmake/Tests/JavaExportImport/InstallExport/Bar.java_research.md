# Research: sources/cmake/Tests/JavaExportImport/InstallExport/Bar.java

File profile: Java source fixture; 11 lines / 103 characters.
Suite context: `JavaExportImport`. Java export/import package generation and nested-build coverage.

## Purpose
This source supports the `JavaExportImport` fixture by defining symbols such as `Bar, printName, println`. The implementation is intentionally small so the test isolates build-graph or toolchain behavior instead of business logic.

## Important APIs/Data Structures
Declared classes: `Bar` Methods in play: `Bar, printName, println`

## Control Flow
Execution is lightweight and purpose-built for the surrounding test: the file exposes only the minimal control flow needed to compile, link, parse, or validate a specific behavior.

## Dependencies
The class depends mostly on the enclosing Java/CMake build wiring rather than on an extensive API surface.

## Integration Points
`sources/cmake/Tests/JavaExportImport/InstallExport/Bar.java` integrates as a fixture source within the `JavaExportImport` test tree, giving the surrounding `CMakeLists.txt` files concrete compilation, linkage, or runtime inputs.

## Risks
The nested exporter/importer flow has many moving parts, so failures can reflect cache, install-tree, or package lookup issues.

## Test/Build Signals
Build/test signals are small and concrete: the file acts as a compile/link fixture for the enclosing test.
