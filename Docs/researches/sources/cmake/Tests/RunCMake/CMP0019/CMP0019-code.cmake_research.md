# Research: sources/cmake/Tests/RunCMake/CMP0019/CMP0019-code.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `set, set, set` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Primary commands: `set()`, `add_custom_target()`, `include_directories()`, `link_directories()`, `link_libraries()`, `set_property()`

## Control Flow
The active steps are mostly side effects from `add_custom_target()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
The file has no rich internal dependency list; it is mainly consumed directly by its neighboring test harness files.

## Integration Points
Within the allowed subset, it is referenced by `CMP0019-NEW.cmake`.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream.

## Test/Build Signals
Test/build signals come from `add_custom_target()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
