# Research: sources/cmake/Tests/RunCMake/MetaCompileFeatures/CXX.cmake

## Purpose
This CMake script defines reusable test logic around `check_language_feature_flags` and drives a targeted `MetaCompileFeatures` scenario through CMake commands such as `enable_language, function, if, get_property`.

## Important APIs/Data Structures
Defined macros/functions: `check_language_feature_flags`. Primary CMake commands: `enable_language, function, if, get_property, list, message, endif, string`. Key variables referenced: `lang, level, lang_lower, known_name, known_features, meta_name`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `enable_language` and continues through `function, if, get_property, list, message` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `a.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `MetaCompileFeatures` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `enable_language, function, if, get_property, list, message`. Companion artifacts mentioned in-file: `a.c`. File snapshot: enable_language(CXX) function(check_language_feature_flags lang level) if(CMAKE_${lang}${level}_STANDARD_COMPILE_OPTION)
