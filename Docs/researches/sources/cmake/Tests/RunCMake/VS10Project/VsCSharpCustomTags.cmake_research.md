# Research: sources/cmake/Tests/RunCMake/VS10Project/VsCSharpCustomTags.cmake

## Purpose
This CMake fixture defines the `VsCSharpCustomTags` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: enable_language, set, foreach, list, file, string, set_source_files_properties, endforeach, add_library. Notable variables/properties: VS_CSHARP_, CMAKE_CURRENT_BINARY_DIR, APPEND, TOUCH, TOUPPER, PROPERTIES.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: VsCSharpCustomTags-check.cmake, VsCSharpCustomTags-stderr.txt Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: enable_language, set, foreach, list, file, string, set_source_files_properties, endforeach Local companions: VsCSharpCustomTags-check.cmake, VsCSharpCustomTags-stderr.txt File snapshot: enable_language(CSharp) # test VS_CSHARP_* for the following extensions set(fileExtensions "cs" "png" "jpg" "xml" "settings") # set(tagName "MyCustomTag") set(tagValue "MyCustomValue") set(fileNames) foreach(e ${fileExtensions}) set(currentFile "${CMAKE_CURREN
