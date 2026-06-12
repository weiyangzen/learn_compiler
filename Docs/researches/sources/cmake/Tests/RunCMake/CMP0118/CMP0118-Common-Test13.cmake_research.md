# Research: sources/cmake/Tests/RunCMake/CMP0118/CMP0118-Common-Test13.cmake

## Purpose
This helper script factors shared setup for a family of policy or dependency tests so multiple cases can reuse the same assertions with different policy modes.

## Important APIs/Data Structures
Primary commands: `include()`, `add_custom_target()`, `target_sources()`, `add_custom_command()`, `add_subdirectory()`, `get_and_print_GENERATED_property()` Named artifacts: `/CMP0118-Common-Helper.cmake`, `/Generated_source0.txt`, `/Generated_source1.txt`, `/Generated_source2.txt`, `/Generated_source3.txt`, `/Generated_source4.txt`

## Control Flow
The active steps are mostly side effects from `add_custom_target()`, `add_custom_command()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include `include(${CMAKE_CURRENT_LIST_DIR}/CMP0118-Common-Helper.cmake)`, `add_subdirectory(subdir-Common-Test13)`, `/CMP0118-Common-Helper.cmake`, `/Generated_source0.txt`, `/Generated_source1.txt`, `/Generated_source2.txt`, `/Generated_source3.txt`, `/Generated_source4.txt`.

## Integration Points
Within the allowed subset, it is referenced by `CMP0118-NEW-Test13.cmake`, `CMP0118-OLD-Test13.cmake`.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream.

## Test/Build Signals
Test/build signals come from `add_custom_target()`, `add_custom_command()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
