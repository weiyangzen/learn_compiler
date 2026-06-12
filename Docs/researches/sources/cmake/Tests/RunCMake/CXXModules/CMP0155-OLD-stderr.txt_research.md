# Research: sources/cmake/Tests/RunCMake/CXXModules/CMP0155-OLD-stderr.txt

## Purpose
File facts: extension `.txt`, 12 lines, 615 characters, located under `sources/cmake/Tests/RunCMake/CXXModules`.
- Captures expected stderr output for a RunCMake/CTest case, typically using regex-friendly text so the harness can tolerate path and line-number variation.

## Important APIs/Data Structures
- Primary data structure is an ordered text fixture with 12 lines; the first significant line is `^CMake Warning \(deprecated\) at CMP0155-OLD\.cmake:[0-9]+ \(cmake_policy\):`.
- Recurring semantic markers in the fixture include: warning, cmake.

## Control Flow
- The file itself has no executable flow; the harness reads it after running a case and performs exact or regex-oriented comparison against observed output.
- Many lines are regex-shaped, so comparison flow intentionally abstracts over environment-specific paths, numbers, and generator details.

## Dependencies
- Coupled to sibling scenario scripts such as sources/cmake/Tests/RunCMake/CXXModules/CMP0155-OLD.cmake, sources/cmake/Tests/RunCMake/CXXModules/CMP0155-OLD-stderr.txt that are expected to emit this output shape.

## Integration Points
- Integrates at the assertion boundary: it does not influence execution directly, but it defines what the harness considers a pass or failure.
- Also documents user-visible diagnostics from lower layers such as CMake, CTest, or the platform signal/timeout machinery.

## Risks
- Expectation files are brittle when message wording, stack formatting, or platform-specific diagnostics change upstream.
- Because the file encodes outward-facing behavior, unreviewed fixture updates can accidentally mask real regressions in scheduling, timeout, or generator logic.

## Test/Build Signals
- Negative-path signal is expressed here; matching stderr means the failure mode is stable and correctly diagnosed.
