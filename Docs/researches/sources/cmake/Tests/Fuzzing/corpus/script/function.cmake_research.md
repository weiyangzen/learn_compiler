# Research: sources/cmake/Tests/Fuzzing/corpus/script/function.cmake

File profile: CMake helper script; 7 lines / 184 characters.
Suite context: `Fuzzing`. CMake fuzzing coverage for parsers, evaluators, and seed corpora.

## Purpose
It is a helper CMake script, using commands including `function, message, set, endfunction, my_func`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `function, message, set, endfunction, my_func`

## Control Flow
CMake processes the script top-to-bottom, with notable control points through `function`.

## Dependencies
Dependencies are mostly implicit in CMake itself: built-in commands, generator properties, and whatever toolchain the test enables.

## Integration Points
`sources/cmake/Tests/Fuzzing/corpus/script/function.cmake` integrates by seeding the `Fuzzing` fuzzing corpus. The file is discovered by fuzzing infrastructure or copied into a corpus directory so mutations start from a meaningful baseline.

## Risks
Coverage quality depends on parser depth limits and the diversity of corpus seeds; tiny fixtures may miss stateful parser interactions.

## Test/Build Signals
The file's main signal is successful CMake configure/generate behavior under the intended generator and policy settings.
