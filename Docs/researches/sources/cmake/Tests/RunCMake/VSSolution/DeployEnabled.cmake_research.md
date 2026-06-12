# Research: sources/cmake/Tests/RunCMake/VSSolution/DeployEnabled.cmake

## Purpose
This CMake fixture defines the `DeployEnabled` scenario in `VSSolution`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: enable_language, set, add_library, set_target_properties, add_custom_target. Notable variables/properties: CXX, DEPLOY_DIR, SHARED, PROPERTIES, VS_SOLUTION_DEPLOY, NOT, CONFIG, TRUE.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: foo.cpp, DeployEnabled-check-sln.cmake, DeployEnabled-check-slnx.cmake, DeployEnabled-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VSSolution/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: enable_language, set, add_library, set_target_properties, add_custom_target Local companions: foo.cpp, DeployEnabled-check-sln.cmake, DeployEnabled-check-slnx.cmake, DeployEnabled-check.cmake File snapshot: enable_language(CXX) set(DEPLOY_DIR "temp\\foodir" ) add_library(foo SHARED foo.cpp) set_target_properties(foo PROPERTIES VS_SOLUTION_DEPLOY $<NOT:$<CONFIG:Release>> ) add_custom_target(utility) set_target_properties(utility PROPERTIES VS_SOLUTION_DEPLOY TRUE 
