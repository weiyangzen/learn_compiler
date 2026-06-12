# Research: sources/cmake/Tests/RunCMake/CXXModulesCompile/mixed-bmi-compatibility/consumer20.cxx

## Purpose
This source file acts as a C++ modules fixture, provides a tiny executable entry point for the test, pulls in just enough headers to make the scenario observable in the `mixed-bmi-compatibility` test case. Its implementation is intentionally small so the surrounding CMake logic, not the program itself, remains the main subject under test.

## Important APIs/Data Structures
Module/import surface: importable. Headers: iostream. Functions or entry points: main.

## Control Flow
Control flow is intentionally shallow: module declarations/imports appear first, then a tiny function body or exported wrapper proves that dependency scanning and BMI wiring worked.

## Dependencies
Header dependencies: iostream. Module dependencies: importable.

## Integration Points
The file integrates with `sources/cmake/Tests/RunCMake/CXXModulesCompile/mixed-bmi-compatibility` as a leaf compile unit. Its source-level behavior is only meaningful in combination with the local `CMakeLists.txt`, module file sets, and any `RunCMake` driver/check scripts that decide whether the build result is correct.

## Risks
module names, partition visibility, and import ordering are sensitive to compiler front-end differences. runtime behavior is trivial, so a passing executable does not prove much beyond successful compilation/linkage.

## Test/Build Signals
Build/test signals come from successfully compiling this .cxx file and running the resulting executable. Observed functions: main. File snapshot: #include <iostream> import importable; int main() {   std::cout << "from_import() = " << from_import() << '\n';
