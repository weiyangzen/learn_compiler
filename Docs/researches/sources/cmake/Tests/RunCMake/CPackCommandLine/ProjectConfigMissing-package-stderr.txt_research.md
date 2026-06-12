# Research: sources/cmake/Tests/RunCMake/CPackCommandLine/ProjectConfigMissing-package-stderr.txt

File profile: text fixture; 1 lines / 71 characters.
Suite context: `CPackCommandLine`. RunCMake coverage for `cpack` command-line behavior, project config resolution, and multi-config flows.

## Purpose
This text fixture captures expected stderr/stdout, menu text, licenses, example payload content, or other inert data consumed by the surrounding RunCMake scenario.

## Important APIs/Data Structures
Important data is encoded directly in the fixture text, including tokens such as `Warning:`, `CPACK_PROJECT_CONFIG_FILE`, `found:`, `missing`.

## Control Flow
There is no internal control flow; the file is pure fixture data consumed by another script.

## Dependencies
This fixture depends on the enclosing `CPackCommandLine` scenario to load it at the correct step; by itself it has no executable dependency graph.

## Integration Points
The file is consumed indirectly through `CPackCommandLine` verification logic, usually by comparison against generated stdout/stderr or package metadata. Its path `sources/cmake/Tests/RunCMake/CPackCommandLine/ProjectConfigMissing-package-stderr.txt` is part of the test contract.

## Risks
Line-based stderr baselines are sensitive to wording changes across tool versions and platforms.

## Test/Build Signals
The signal is exact or regex-based output matching against this fixture.
