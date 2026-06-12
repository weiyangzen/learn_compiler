# Research: sources/cmake/Tests/RunCMake/CMP0118/CMP0118-Common-Test2b.cmake

## Purpose
This helper script factors shared setup for a family of policy or dependency tests so multiple cases can reuse the same assertions with different policy modes.

## Important APIs/Data Structures
Primary commands: `add_custom_target()`, `target_sources()`, `set_source_files_properties()`, `get_source_file_property()`, `message()` Named artifacts: `/GeneratedMain.txt`

## Control Flow
The active steps are mostly side effects from `add_custom_target()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include `/GeneratedMain.txt`.

## Integration Points
Within the allowed subset, it is referenced by `CMP0118-NEW-Test2b.cmake`, `CMP0118-OLD-Test2b.cmake`.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream.

## Test/Build Signals
Test/build signals come from `add_custom_target()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
