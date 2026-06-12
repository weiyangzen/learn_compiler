# Research: sources/cmake/Tests/RunCMake/CMP0163/CMP0163-Common-Test2b.cmake

## Purpose
This file is a shared CMP0163 scenario body. Per-policy wrapper scripts include it so the same source-property experiment can be executed under different combinations of CMP0163 and CMP0118 behavior.

## Important APIs/Data Structures
Key commands: `add_custom_target`, `target_sources`, `set_source_files_properties`, `get_source_file_property`, `message`. Important variables/properties: `CMAKE_CURRENT_BINARY_DIR`, `GENERATED`.

## Control Flow
The script executes top to bottom without custom looping; the test behavior comes from the order of CMake commands and the policy state in effect while they run.

## Dependencies
This file depends on the surrounding RunCMake directory setup and default CMake built-in commands.

## Integration Points
The file is included by wrapper cases such as `CMP0163-OLD-Test2b.cmake`, `CMP0163-WARN-Test2b.cmake`, which lets one implementation be exercised under different policy settings.

## Risks
The test is tightly coupled to the current semantics of the named policy, so upstream policy churn can invalidate the report quickly.

## Test/Build Signals
The file emits direct configure-time signals through CMake messages or property/diagnostic checks, so success depends on those checks remaining aligned with the current CMake implementation.
