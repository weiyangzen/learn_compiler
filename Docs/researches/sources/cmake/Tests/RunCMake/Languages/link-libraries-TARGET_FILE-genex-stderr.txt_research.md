# Research: sources/cmake/Tests/RunCMake/Languages/link-libraries-TARGET_FILE-genex-stderr.txt

## Purpose
This golden stderr file records the diagnostic stream expected from the paired RunCMake scenario. It fixes the failure or warning contract that the test harness compares against.

## Important APIs/Data Structures
Important structures are textual assertions rather than APIs. Representative lines include: `CMake Error at link-libraries-TARGET_FILE-genex\.cmake:[0-9]+ \(target_link_libraries\):; Error evaluating generator expression:; \$<TARGET_FILE:foo>; Expressions which require the linker language may not be used while`.

## Control Flow
There is no executable control flow in the file itself. Its effective flow is upstream: a failing or warning scenario emits diagnostics, and the harness compares this file against actual stderr.

## Dependencies
Its primary dependency is the paired RunCMake scenario that produces comparable output.

## Integration Points
It integrates as a golden file for the `link-libraries-TARGET_FILE-genex` scenario and is consumed by the RunCMake harness rather than executed directly.

## Risks
Golden outputs are brittle when diagnostics, formatting, or toolchain wording changes.

## Test/Build Signals
Expected log snippets: `CMake Error at link-libraries-TARGET_FILE-genex\.cmake:[0-9]+ \(target_link_libraries\):; Error evaluating generator expression:; \$<TARGET_FILE:foo>`. File snapshot: CMake Error at link-libraries-TARGET_FILE-genex\.cmake:[0-9]+ \(target_link_libraries\): Error evaluating generator expression: \$<TARGET_FILE:foo>
