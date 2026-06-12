# Research: sources/cmake/Tests/RunCMake/BuildDepends/FortranIncludeNoPreprocess.f

## Purpose
This file is a small test artifact used by the selected RunCMake subset.

## Important APIs/Data Structures
Important patterns: `PROGRAM FortranIncludeNoPreprocess` `INCLUDE 'no_preprocess.inc'` `END`

## Control Flow
This file contributes passive data rather than executable control flow.

## Dependencies
Dependencies visible in the file include `no_preprocess.in`.

## Integration Points
Within the allowed subset, it is referenced by `FortranInclude.cmake`.

## Risks
Key risks are that the file is narrowly scoped, but its value depends on neighboring harness logic staying aligned with the encoded expectation.

## Test/Build Signals
This artifact contributes passive build/test data rather than producing a standalone signal.
