# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/location-overflow-test-pr120061-2.h

## Purpose
This second helper header for PR 120061 exists to deepen the include stack without adding semantic noise. It helps reproduce the preprocessor line-map condition under overflowed locations.

## Important APIs/Data Structures
The header is effectively empty. Its role is to participate in include sequencing and affect line-map transitions, not to declare APIs or structures.

## Control Flow
The top-level `.c` includes `-1.h`, which includes this header and then resumes in the parent source for the `static_assert`. The header itself introduces no declarations that alter control or semantic state.

## Dependencies
It depends only on being reachable from the parent header and on the plugin manipulating base locations. There are no code-level dependencies.

## Integration Points
Its integration point is purely structural inside `location-overflow-test-pr120061.c`’s include graph. The success criteria are owned by the top-level test driver.

## Risks
Because it is structurally significant despite being nearly empty, edits that appear harmless can still change line-map behavior and break the regression. That is its primary maintenance risk.

## Test/Build Signals
No standalone signals exist. It is indirectly validated by the parent source’s `static_assert` and `scan-file` directive.

