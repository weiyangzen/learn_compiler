# Research: sources/cmake/Tests/RunCMake/VS10Project/VsFrameworkReference.cmake

## Purpose
This CMake fixture defines the `VsFrameworkReference` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: enable_language, add_executable, set_target_properties. Notable variables/properties: CXX, PROPERTIES, COMMON_LANGUAGE_RUNTIME, DOTNET_TARGET_FRAMEWORK, VS_FRAMEWORK_REFERENCES, WPF.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: foo.cpp, VsFrameworkReference-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: enable_language, add_executable, set_target_properties Local companions: foo.cpp, VsFrameworkReference-check.cmake File snapshot: enable_language(CXX) add_executable(foo foo.cpp) set_target_properties(foo PROPERTIES COMMON_LANGUAGE_RUNTIME "netcore" DOTNET_TARGET_FRAMEWORK "net8.0-windows" VS_FRAMEWORK_REFERENCES "Microsoft.WindowsDesktop.App.WPF")
