# Research: sources/cmake/Tests/RunCMake/VS10Project/VsCSharpDeployFiles.cmake

## Purpose
This CMake fixture defines the `VsCSharpDeployFiles` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: enable_language, set, foreach, message, file, endforeach, set_source_files_properties, add_library. Notable variables/properties: CMAKE_CURRENT_BINARY_DIR, STATUS, TOUCH, PROPERTIES, VS_COPY_TO_OUT_DIR, SHARED.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: VsCSharpDeployFiles-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: enable_language, set, foreach, message, file, endforeach, set_source_files_properties, add_library Local companions: VsCSharpDeployFiles-check.cmake File snapshot: enable_language(CSharp) set(fileNames "${CMAKE_CURRENT_BINARY_DIR}/content1.txt" "${CMAKE_CURRENT_BINARY_DIR}/content2.txt" "${CMAKE_CURRENT_BINARY_DIR}/content3.txt") foreach(f ${fileNames}) message(STATUS "touch ${f}") file(TOUCH ${f}) endforeach() set_sourc
