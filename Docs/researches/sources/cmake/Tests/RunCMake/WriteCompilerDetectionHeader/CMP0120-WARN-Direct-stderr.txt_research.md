# Research: sources/cmake/Tests/RunCMake/WriteCompilerDetectionHeader/CMP0120-WARN-Direct-stderr.txt

## Purpose
Expected output fixture for a `WriteCompilerDetectionHeader` policy or invalid-argument case. The RunCMake harness uses it as the text oracle for configure results.

## Important APIs/Data Structures
Plain-text test fixture keyed by filename convention.

## Control Flow
No internal control flow; the file is read by the harness after the associated scenario runs.

## Dependencies
Depends on stable CMake diagnostic wording for the scenario named by the file stem.

## Integration Points
Paired with the `.cmake` case of the same stem and consumed by RunCMake automatic matching.

## Risks
Diagnostic fixtures are especially brittle in this family because policy and deprecation wording tends to evolve. The current fixture has 9 line(s).

## Test/Build Signals
The payload records the expected outcome channel for the scenario. Current leading content: `^CMake Warning \(author\) at [^
]*/Modules/WriteCompilerDetectionHeader\.cmake:[0-9]+ \(message\):
  The WriteCompilerDe`
