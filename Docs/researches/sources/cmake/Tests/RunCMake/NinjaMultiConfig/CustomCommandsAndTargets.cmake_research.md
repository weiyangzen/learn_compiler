# Research: sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandsAndTargets.cmake

## Purpose
This file defines the `CustomCommandsAndTargets` CMake test case in the `NinjaMultiConfig` suite. It configures a minimal project or target graph intended to exercise custom commands and targets, usually by emitting generator state that sibling check or output fixtures validate. The case body is 53 lines.

## Important APIs/Data Structures
- Defined helpers: function `get_write_file_command`, function `create_targets`.
- Dominant CMake commands: `set`, `enable_language`, `file`, `function`, `endfunction`, `get_write_file_command`, `add_custom_command`, `add_custom_target`, `add_executable`, `add_subdirectory`.
- Declared build objects: targets `${prefix}PostBuild`, `RootExe`, `LeafExe`, `${prefix}Command`, `${prefix}Target`, `${prefix}TargetPostBuild`, `RootCustom`, `LeafCustom`; outputs `${prefix}Command.txt`, `main.c`.
- Included modules/scripts: `${CMAKE_CURRENT_LIST_DIR}/Common.cmake`.
- Important state variables: `CMAKE_INTERMEDIATE_DIR_STRATEGY`, `TARGET_BYPRODUCTS_`, `TARGET_BYPRODUCTS_LeafExe`, `TARGET_BYPRODUCTS_RootCustom`.

## Control Flow
The case configures its behavior through the top-level sequence `set` -> `enable_language` -> `file` -> `function` -> `endfunction` -> `get_write_file_command` -> `add_custom_command` -> `add_custom_target`. When the harness loads this file, those commands materialize a tiny target graph, file-generation rule, or property assignment whose generated build files become the real subject of the test.

## Dependencies
- Included scripts/modules: `${CMAKE_CURRENT_LIST_DIR}/Common.cmake`.
- Local file references in the same test directory: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/Common.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/WriteFile.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/main.c`.
- Nearest harness file: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- Related same-directory fixtures/cases: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandsAndTargets-debug-command-ninja-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandsAndTargets-debug-in-release-graph-postbuild-build-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandsAndTargets-debug-target-build-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandsAndTargets-debug-targetpostbuild-build-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandsAndTargets-minsizerel-command-ninja-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandsAndTargets-release-clean-build-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandsAndTargets-release-command-build-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandsAndTargets-release-leaf-byproduct-ninja-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandsAndTargets-release-leaf-custom-ninja-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandsAndTargets-release-leaf-exe-ninja-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandsAndTargets-release-postbuild-ninja-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandsAndTargets-release-target-ninja-check.cmake`.
- The script itself reaches into sibling artifacts such as `sources/cmake/Tests/RunCMake/NinjaMultiConfig/Common.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/WriteFile.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/main.c`.

## Risks
- Because the case is intentionally minimal, it may only cover the narrow path encoded here. Related behaviors can regress elsewhere if they do not produce the same generated-file shape or target graph.
- Configuration-dependent generator expressions make the case especially sensitive to single-config versus multi-config semantics and file naming.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`.
- Configured targets: `${prefix}PostBuild`, `RootExe`, `LeafExe`, `${prefix}Command`, `${prefix}Target`, `${prefix}TargetPostBuild`, `RootCustom`, `LeafCustom`.
- Generated outputs named in the script: `${prefix}Command.txt`, `main.c`.
- Paired artifacts available in the same directory: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandsAndTargets-debug-command-ninja-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandsAndTargets-debug-in-release-graph-postbuild-build-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandsAndTargets-debug-target-build-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandsAndTargets-debug-targetpostbuild-build-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandsAndTargets-minsizerel-command-ninja-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandsAndTargets-release-clean-build-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandsAndTargets-release-command-build-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandsAndTargets-release-leaf-byproduct-ninja-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandsAndTargets-release-leaf-custom-ninja-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandsAndTargets-release-leaf-exe-ninja-check.cmake`.
