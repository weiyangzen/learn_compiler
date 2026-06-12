# Research: sources/cmake/Tests/RunCMake/XcFramework/create-executable-target-incomplete-link-phase-stderr.txt

## Purpose
Expected output fixture for one XCFramework create/import failure or one import-path echo case. The family driver uses it to validate CMake/Xcode textual behavior.

## Important APIs/Data Structures
Plain-text fixture bound to a scenario by filename convention.

## Control Flow
No executable control flow; the RunCMake harness reads the file after the corresponding build or configure command completes.

## Dependencies
Depends on stable XCFramework-related diagnostics or echoed target-file locations.

## Integration Points
Paired with create/import scenarios of the same stem, especially incomplete-bundle and import-path cases.

## Risks
These fixtures are sensitive to path formatting and Xcode/CMake wording changes. Current size: 11 line(s).

## Test/Build Signals
The file captures the expected output channel. Current leading content: `CMake Error at create-executable-target\.cmake:[0-9]+ \(target_link_libraries\):
  Unable to find suitable library in:

`
