# Research: sources/cmake/Tests/RunCMake/CUDA_architectures/architectures-suffix-stdout.txt

## Purpose
File facts: extension `.txt`, 4 lines, 240 characters, located under `sources/cmake/Tests/RunCMake/CUDA_architectures`.
- Captures expected stdout or status output for a RunCMake/CTest case and therefore documents the externally visible success-path behavior.

## Important APIs/Data Structures
- Primary data structure is an ordered text fixture with 4 lines; the first significant line is `-- CMAKE_CUDA_ARCHITECTURES='[0-9]+-real;[0-9]+-virtual;'`.
- Recurring semantic markers in the fixture include: cmake, cuda.

## Control Flow
- The file itself has no executable flow; the harness reads it after running a case and performs exact or regex-oriented comparison against observed output.

## Dependencies
- Coupled to sibling scenario scripts such as sources/cmake/Tests/RunCMake/CUDA_architectures/architectures-suffix-stdout.txt, sources/cmake/Tests/RunCMake/CUDA_architectures/architectures-suffix.cmake that are expected to emit this output shape.

## Integration Points
- Integrates at the assertion boundary: it does not influence execution directly, but it defines what the harness considers a pass or failure.

## Risks
- Expectation files are brittle when message wording, stack formatting, or platform-specific diagnostics change upstream.
- Because the file encodes outward-facing behavior, unreviewed fixture updates can accidentally mask real regressions in scheduling, timeout, or generator logic.

## Test/Build Signals
- Positive-path signal is expressed here; matching stdout indicates the case emitted the expected status trace.
