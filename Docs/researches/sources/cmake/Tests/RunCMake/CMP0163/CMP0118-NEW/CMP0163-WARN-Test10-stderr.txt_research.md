# Research: sources/cmake/Tests/RunCMake/CMP0163/CMP0118-NEW/CMP0163-WARN-Test10-stderr.txt

## Purpose
This stderr fixture is a pure GENERATED-property matrix for `CMP0163-WARN-Test10-stderr.txt`. It captures how the test body reports the `GENERATED` state across several source labels without requiring a terminal configure failure.

## Important APIs/Data Structures
Repeated `Generated_*.txt` observation lines organized as regex-safe golden text. The important data structure is the ordered stderr transcript itself, represented as regex-escaped lines rather than executable code.

## Control Flow
The harness compares an ordered table of 42 observations across 8 unique labels. There is no trailing missing-source block, so the file is centered on state observation rather than failure propagation.

## Dependencies
It depends on the common test emitting source labels deterministically and on the wrapper choosing a policy combination that leaves the run in an inspectable state.

## Integration Points
It integrates with CMP0163-WARN-Test10.cmake and serves as the detailed state oracle when a single scalar result file would be too lossy.

## Risks
Matrix fixtures are sensitive to any reordering of observations or renaming of generated files. They also encode a lot of state in plain text, which can make intended behavior harder to infer without the sibling wrapper.

## Test/Build Signals
The table contains 24 `GENERATED=1` rows and 18 `GENERATED=0` rows across source slot 42.
