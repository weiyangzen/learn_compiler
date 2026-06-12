# Research: sources/cmake/Tests/RunCMake/BuildDepends/ExternalProjectCacheArgs-build1-stdout.txt

## Purpose
This fixture records expected stdout content for the paired test case, capturing observable build or configure behavior that should remain stable.

## Important APIs/Data Structures
Important patterns: `.*configured with: first` `.*second_cache_arg is undefined`

## Control Flow
There is no executable control flow here; the harness reads this file as a golden output and compares it against the paired configure or build invocation.

## Dependencies
The file has no rich internal dependency list; it is mainly consumed directly by its neighboring test harness files.

## Integration Points
This file integrates as a golden artifact beside the case script with the same stem; the RunCMake harness loads it indirectly by naming convention.

## Risks
Key risks are that golden-output fixtures are brittle when diagnostic wording, paths, or regex escaping changes.

## Test/Build Signals
The main signal is the `stdout` fixture itself: a passing test means the harness observed output that matched this file closely enough for the paired case stem.
