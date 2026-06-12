# Research: sources/cmake/Tests/RunCMake/RunCPack/AppWiX/license.txt

## Purpose
Text fixture for the `RunCPack` suite. It serves as license payload installed or packaged by the suite to validate metadata propagation.

## Important APIs/Data Structures
- Key payload fragments/tokens: `﻿hello world`, `merhaba dünya`, `ハローワールド`, `привет мир`, `مرحبا العالم`
- Important data structure is the raw line-oriented payload; ordering, spacing, and punctuation are usually significant because the harness compares text literally or with narrow regex matching.

## Control Flow
- The file has no executable control flow. The surrounding RunCMake logic reads it as expected output, parser input, or install/package metadata and then branches based on comparison success or failure.

## Dependencies
- It depends on the associated case script and RunCMake harness conventions for naming expected output fixtures.
- Listed sibling integration files: `CMakeLists.txt`

## Integration Points
- Integration happens through literal file reads by the suite runner, build verification script, or parser under test. This makes byte-for-byte stability part of the public contract.

## Risks
- Golden text fixtures are brittle to wording, path normalization, line-ending changes, and version churn. Even semantically harmless diagnostic changes can invalidate the test.
- Encoding is part of the scenario here; editors or tooling that normalize BOMs, NULs, or newlines can destroy the condition the test is meant to preserve.

## Test/Build Signals
- Build/test signal: 9 lines (8 non-empty), UTF-8 BOM; success comes from exact or regex-based comparison during configure/build/install verification.
