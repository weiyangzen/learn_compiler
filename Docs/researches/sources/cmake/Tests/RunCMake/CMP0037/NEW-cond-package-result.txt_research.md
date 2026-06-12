# Research: sources/cmake/Tests/RunCMake/CMP0037/NEW-cond-package-result.txt

## Purpose
This fixture records the expected success or failure classification for the paired test case so the harness can distinguish intentional errors from regressions.

## Important APIs/Data Structures
Important patterns: `1`

## Control Flow
There is no executable control flow here; the harness reads this file as a golden output and compares it against the paired configure or build invocation.

## Dependencies
The file has no rich internal dependency list; it is mainly consumed directly by its neighboring test harness files.

## Integration Points
Its closest sibling integration points are `NEW-cond-package-stderr.txt`, `NEW-cond-package.cmake`, `NEW-cond-package_source-result.txt`, `NEW-cond-package_source-stderr.txt`, `NEW-cond-package_source.cmake`.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream; golden-output fixtures are brittle when diagnostic wording, paths, or regex escaping changes.

## Test/Build Signals
The main signal is the `result` fixture itself: a passing test means the harness observed output that matched this file closely enough for the paired case stem.
