# Research: sources/cmake/Tests/Fuzzing/xml_parser_fuzzer.cc

File profile: C or C++ source fixture; 27 lines / 566 characters.
Suite context: `Fuzzing`. CMake fuzzing coverage for parsers, evaluators, and seed corpora.

## Purpose
This file is a libFuzzer harness for the `Fuzzing` suite. It converts arbitrary bytes into calls on a CMake parser or utility layer and expands coverage by exercising success and failure paths.

## Important APIs/Data Structures
Included headers: `stdint.h, stdio.h, stdlib.h, cmXMLParser.h` Notable functions/macros in use: `LLVMFuzzerTestOneInput, fopen, fwrite, fclose, ParseFile, remove`

## Control Flow
The entry point is `LLVMFuzzerTestOneInput`, which performs parser invocation before returning without preserving state between invocations.

## Dependencies
Direct dependencies are the included headers `stdint.h, stdio.h, stdlib.h, cmXMLParser.h` plus the build-system target relationships established by the surrounding test.

## Integration Points
`sources/cmake/Tests/Fuzzing/xml_parser_fuzzer.cc` integrates as a libFuzzer entry point. It bridges raw bytes into a specific parser or algorithm implementation and complements the sibling corpus seeds in the same test tree.

## Risks
Coverage quality depends on parser depth limits and the diversity of corpus seeds; tiny fixtures may miss stateful parser interactions.

## Test/Build Signals
The signal is harness stability under fuzzing: successful runs avoid crashes while still traversing parser and accessor code paths.
