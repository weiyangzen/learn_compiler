# Research: sources/cmake/Tests/RunCMake/CXXModulesCompile/imp-std-not-in-exp-install/uses-std.cxx

## Purpose
This source file acts as a C++ modules fixture in the `imp-std-not-in-exp-install` test case. Its implementation is intentionally small so the surrounding CMake logic, not the program itself, remains the main subject under test.

## Important APIs/Data Structures
Module/import surface: uses_std, std. Functions or entry points: f. Exported declarations are present and shape what sibling targets can import.

## Control Flow
Control flow is intentionally shallow: module declarations/imports appear first, then a tiny function body or exported wrapper proves that dependency scanning and BMI wiring worked.

## Dependencies
Module dependencies: uses_std, std.

## Integration Points
The file integrates with `sources/cmake/Tests/RunCMake/CXXModulesCompile/imp-std-not-in-exp-install` as a leaf compile unit. Its source-level behavior is only meaningful in combination with the local `CMakeLists.txt`, module file sets, and any `RunCMake` driver/check scripts that decide whether the build result is correct.

## Risks
module names, partition visibility, and import ordering are sensitive to compiler front-end differences. the scenario depends on experimental `import std` support and package-export rules.

## Test/Build Signals
Build/test signals come from successfully compiling this .cxx file. Observed functions: f. File snapshot: export module uses_std; import std; export int f() {   return 0;
