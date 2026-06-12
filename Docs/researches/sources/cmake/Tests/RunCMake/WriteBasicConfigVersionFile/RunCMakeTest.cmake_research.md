# Research: sources/cmake/Tests/RunCMake/WriteBasicConfigVersionFile/RunCMakeTest.cmake

## Purpose
Dispatches the `WriteBasicConfigVersionFile` regression scenarios covering compatibility algorithms, architecture independence, leading zero handling, and a deprecated alias path.

## Important APIs/Data Structures
Uses `include(RunCMake)` and four `run_cmake(...)` calls. The scenario names themselves are the important control data.

## Control Flow
Runs `All`, `ArchIndependent`, `LeadingZeroes`, and `ExactVersionDeprecatedAlias` in sequence.

## Dependencies
Depends on the sibling scenario files and the `WriteBasicConfigVersionFile` module under test.

## Integration Points
Acts as the family-level hub; the real validation lives in the included scenario files that generate and then re-include config-version scripts.

## Risks
Low local risk; it mostly codifies which scenarios belong in the family.

## Test/Build Signals
A successful family run means each scenario completed without `message(SEND_ERROR)` or fatal errors while exercising the helper module.
