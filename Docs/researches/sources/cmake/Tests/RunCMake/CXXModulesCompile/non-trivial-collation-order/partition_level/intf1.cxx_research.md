# Research: sources/cmake/Tests/RunCMake/CXXModulesCompile/non-trivial-collation-order/partition_level/intf1.cxx

## Purpose
This source file acts as a C++ modules fixture in the `partition_level` test case. Its implementation is intentionally small so the surrounding CMake logic, not the program itself, remains the main subject under test.

## Important APIs/Data Structures
Module/import surface: partition_level:intf1, :impl7. Functions or entry points: intf1. Exported declarations are present and shape what sibling targets can import.

## Control Flow
Control flow is intentionally shallow: module declarations/imports appear first, then a tiny function body or exported wrapper proves that dependency scanning and BMI wiring worked.

## Dependencies
Module dependencies: partition_level:intf1, :impl7.

## Integration Points
The file integrates with `sources/cmake/Tests/RunCMake/CXXModulesCompile/non-trivial-collation-order/partition_level` as a leaf compile unit. Its source-level behavior is only meaningful in combination with the local `CMakeLists.txt`, module file sets, and any `RunCMake` driver/check scripts that decide whether the build result is correct.

## Risks
module names, partition visibility, and import ordering are sensitive to compiler front-end differences.

## Test/Build Signals
Build/test signals come from successfully compiling this .cxx file. Observed functions: intf1. File snapshot: export module partition_level:intf1; import :impl7; namespace partition_level { int intf1() {
