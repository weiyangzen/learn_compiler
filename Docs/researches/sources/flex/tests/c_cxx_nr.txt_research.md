# Research: sources/flex/tests/c_cxx_nr.txt

## Purpose
This fixture provides shared token content for a non-reentrant C versus C++ scanner comparison. The duplicated line structure helps verify that both generated modes consume identical input shapes.

## Important APIs / Data Structures
No code APIs are defined here. The data structure is two repeated mixed-token lines combining padded numerics and identifiers.

## Control Flow
A consuming scanner reads the first line, encounters a newline boundary, then repeats the same token stream on the second line. That repetition is useful for spotting any mode-specific state retention.

## Dependencies
The file depends on the C/C++ comparison harness outside this work item. By filename, it is intended for non-reentrant mode.

## Integration Points
Its main integration value is serving as a common input so C and C++ generated scanners can be compared without fixture differences. The mirrored content reduces noise in output diffs.

## Risks
Without the companion scanners, the intended acceptance criteria are inferred from naming. The file is too small to stress allocator, restart, or error-handling paths.

## Test / Build Signals
Expected success is equivalent behavior between paired C and C++ scanners over both lines. Any divergence would suggest backend-specific tokenization or state bugs.
