# Research: sources/cmake/Tests/RunCMake/CMP0163/CMP0118-NEW/CMP0163-WARN-Test9b-stderr.txt

## Purpose
This stderr fixture records a GENERATED-property matrix for multiple path spellings and then expects missing-source failures for `CMP0163-WARN-Test9b-stderr.txt`. It is validating both intermediate property propagation and the final rejection of source paths that are still not acceptable under the selected policy state.

## Important APIs/Data Structures
Regex-escaped filename/property rows, `target_sources()` missing-source diagnostics, and CMake include-stack frames. The important data structure is the ordered stderr transcript itself, represented as regex-escaped lines rather than executable code.

## Control Flow
The output first enumerates 36 property observations across 7 generated-path labels, then emits 3 missing-source diagnostic(s), and finishes with the generate-step failure marker.

## Dependencies
It depends on the common test producing deterministic path labels and on the diagnostic wording for `target_sources()` remaining stable enough for regex matching.

## Integration Points
It is paired with CMP0163-WARN-Test9b-result.txt, CMP0163-WARN-Test9b.cmake and bridges two layers of behavior: pre-error property visibility and final configure/generate rejection.

## Risks
This is one of the most brittle fixture shapes in the subset because it couples to both path-label enumeration and full diagnostic text. Small changes in either can invalidate the golden file.

## Test/Build Signals
The matrix contains 0 `GENERATED=1` observations and 36 `GENERATED=0` observations across source slot 36. Generate-step failure marker: present.
