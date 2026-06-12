# Research: sources/cmake/Tests/Fuzzing/corpus/elf/generate.py

File profile: Python helper script; 109 lines / 3878 characters.
Suite context: `Fuzzing`. CMake fuzzing coverage for parsers, evaluators, and seed corpora.

## Purpose
This script generates deterministic test fixtures used by the fuzzing corpus. Its role is to synthesize minimal but structurally valid inputs that mutate well under fuzzing.

## Important APIs/Data Structures
Imports: `os, struct` Helper functions: `generate_minimal_elf64, generate_minimal_elf32, main`

## Control Flow
Control flow is intentionally short: the file exists to compile, link, or emit a small runtime signal that the surrounding CMake test can validate.

## Dependencies
The script depends only on standard-library modules `os, struct` and the local working directory used to emit corpus files.

## Integration Points
`sources/cmake/Tests/Fuzzing/corpus/elf/generate.py` integrates by seeding the `Fuzzing` fuzzing corpus. The file is discovered by fuzzing infrastructure or copied into a corpus directory so mutations start from a meaningful baseline.

## Risks
Coverage quality depends on parser depth limits and the diversity of corpus seeds; tiny fixtures may miss stateful parser interactions.

## Test/Build Signals
The file primarily contributes fixture data, so its signal is whether the enclosing `Fuzzing` test consumes it successfully.
