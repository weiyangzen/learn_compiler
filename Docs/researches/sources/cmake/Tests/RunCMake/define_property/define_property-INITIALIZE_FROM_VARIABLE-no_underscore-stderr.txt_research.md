# Research: sources/cmake/Tests/RunCMake/define_property/define_property-INITIALIZE_FROM_VARIABLE-no_underscore-stderr.txt

## Purpose
Expected standard error for the `define_property-INITIALIZE_FROM_VARIABLE-no_underscore` case in the `define_property` suite. It serves as a golden snapshot that the RunCMake/RunCTest harness compares against captured output to detect behavior regressions.

## Important APIs/Data Structures
- Primary key is the `define_property-INITIALIZE_FROM_VARIABLE-no_underscore` filename stem, which binds this fixture to the matching test invocation and sibling artifacts.
- Important data structure is the raw text contract itself. Text fixture with 5 lines and 291 bytes used as a regression oracle.
- Sibling artifacts in the same case bundle: define_property-INITIALIZE_FROM_VARIABLE-no_underscore-result.txt, define_property-INITIALIZE_FROM_VARIABLE-no_underscore-stderr.txt.

## Control Flow
- The file is not executed directly; it is loaded by the test harness after the case under test completes.
- Comparison happens after CMake or CTest captures the requested stream or result code, so line ordering and exact wording matter.

## Dependencies
- Depends on the sibling driver and scenario script using the same case stem.
- Also depends on host-specific formatting only to the degree this particular fixture encodes platform-specific output.

## Integration Points
- Integrated through the folder driver `RunCMakeTest.cmake`.
- Forms part of a multi-file oracle when paired with `-stderr`, `-stdout`, `-result`, or `-check.cmake` companions.

## Risks
- Snapshot files are brittle against punctuation, whitespace, and wording changes in CMake/CTest diagnostics.
- When a variant suffix is present, missing the correct platform split can hide or misclassify legitimate host-specific output changes.

## Test/Build Signals
- Starts with `^CMake Error at define_property-INITIALIZE_FROM_VARIABLE-no_underscore\.cmake:[0`.
- Contains 5 non-empty lines of expected output.
- Encodes an error-path expectation rather than a success transcript.
- A dedicated fixture file means the case is asserted at the user-visible output layer, not just by exit status.
