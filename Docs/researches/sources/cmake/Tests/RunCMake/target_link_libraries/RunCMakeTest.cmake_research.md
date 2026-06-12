# Research: sources/cmake/Tests/RunCMake/target_link_libraries/RunCMakeTest.cmake

## Purpose
General `target_link_libraries(...)` regression harness covering legacy policies, imported targets, signature errors, and static/private dependency edge cases.

## Important APIs/Data Structures
Relies on `run_cmake(...)` with temporary `RunCMake_TEST_OPTIONS` for config selection; each named scenario is mapped to a sibling script and expected fixture set.

## Control Flow
The file sets configuration options when needed, runs each scenario sequentially, and resets test options between policy/config-dependent groups.

## Dependencies
Depends on `RunCMake`, sibling scenario scripts, and result/stderr fixtures that encode expected diagnostics or property dumps.

## Integration Points
Acts as the central dispatcher for the standard target-link-libraries RunCMake coverage set.

## Risks
Because this harness mostly dispatches by basename, renamed or missing fixture files can cause silent coverage gaps if not kept in sync.

## Test/Build Signals
Primary regression entry point for non-specialized `target_link_libraries(...)` cases in this test subtree.
