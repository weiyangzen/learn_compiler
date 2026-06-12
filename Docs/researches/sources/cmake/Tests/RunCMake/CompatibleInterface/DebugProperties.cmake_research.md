# Research: sources/cmake/Tests/RunCMake/CompatibleInterface/DebugProperties.cmake

## Purpose
This file is a case script in the `CompatibleInterface` RunCMake suite. It configures targets like `library:iface1`, `library:iface2`, `library:iface3`, `executable:CompatibleInterface` so the harness can observe concrete generator behavior.

## Important APIs/Data Structures
The dominant commands are `set_property`, `add_library`, `set`, `enable_language`, `include`, `add_executable`. Important variables or data carriers include `CMAKE_INCLUDE_CURRENT_DIR`, `CMAKE_DEBUG_TARGET_PROPERTIES`. Project-facing entities include `library:iface1`, `library:iface2`, `library:iface3`, `executable:CompatibleInterface`.

## Control Flow
The file spans about 72 lines and contains 0 `if()` blocks and 0 loops. Execution is mostly declarative unless the harness imports and evaluates it as a script.

## Dependencies
It depends on `GenerateExportHeader`. Adjacent companion files provide expected stdout/stderr/result baselines or post-check scripts. Language enablement, external tools, or generator-specific behavior may also be required depending on the commands present.

## Integration Points
This file participates in the `CompatibleInterface` RunCMake suite, testing transitive interface property compatibility diagnostics and debug reporting across linked targets. Companion fixtures in the same directory include `sources/cmake/Tests/RunCMake/CompatibleInterface/RunCMakeTest.cmake`. The file is consumed either directly by `RunCMakeTest.cmake` or indirectly through a companion check/output fixture that shares the same case stem.

## Risks
These small case scripts are intentionally brittle: even minor wording, policy, or graph-shape changes can require coordinated updates to sibling golden files. Generator- and platform-conditional branches raise the risk of silently diverging behavior across environments, especially when a case reuses a build tree or inspects implementation details.

## Test/Build Signals
Key build signals come from whether the configured commands succeed, fail, or emit the exact diagnostics encoded by sibling `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files.
