# Research: sources/cmake/Tests/RunCMake/CXXModulesCompile/internal-partitions/importable.cxx

## Purpose
This source file acts as a C++ modules fixture, pulls in just enough headers to make the scenario observable in the `internal-partitions` test case. Its implementation is intentionally small so the surrounding CMake logic, not the program itself, remains the main subject under test.

## Important APIs/Data Structures
Module/import surface: importable, :internal_partition. Headers: internal-partitions_export.h. Functions or entry points: from_import. Exported declarations are present and shape what sibling targets can import.

## Control Flow
Control flow is intentionally shallow: module declarations/imports appear first, then a tiny function body or exported wrapper proves that dependency scanning and BMI wiring worked.

## Dependencies
Header dependencies: internal-partitions_export.h. Module dependencies: importable, :internal_partition.

## Integration Points
The file integrates with `sources/cmake/Tests/RunCMake/CXXModulesCompile/internal-partitions` as a leaf compile unit. Its source-level behavior is only meaningful in combination with the local `CMakeLists.txt`, module file sets, and any `RunCMake` driver/check scripts that decide whether the build result is correct.

## Risks
module names, partition visibility, and import ordering are sensitive to compiler front-end differences.

## Test/Build Signals
Build/test signals come from successfully compiling this .cxx file. Observed functions: from_import. File snapshot: export module importable; import :internal_partition; #include "internal-partitions_export.h" export struct module_struct {
