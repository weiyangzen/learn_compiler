# Research: sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandGenerator.cmake

## Purpose
This file defines the `CustomCommandGenerator` CMake test case in the `NinjaMultiConfig` suite. It configures a minimal project or target graph intended to exercise custom command generator, usually by emitting generator state that sibling check or output fixtures validate. The case body is 56 lines.

## Important APIs/Data Structures
- Dominant CMake commands: `enable_language`, `add_library`, `add_executable`, `target_link_libraries`, `add_custom_command`, `file`, `foreach`, `target_compile_definitions`, `target_include_directories`, `endforeach`.
- Declared build objects: targets `generator`, `generated`, `generatorlib`, `generatorobj`, `emptyobj`, `emptyobj2`; outputs `generated.c`, `include/genex/$<CONFIG>/genex_config.h`, `include/intdir/$<CONFIG>/intdir_config.h`.
- Included modules/scripts: `${CMAKE_CURRENT_LIST_DIR}/Common.cmake`.
- Important state variables: `genfiles`.

## Control Flow
The case configures its behavior through the top-level sequence `enable_language` -> `add_library` -> `add_executable` -> `target_link_libraries` -> `add_custom_command` -> `file` -> `foreach` -> `target_compile_definitions`. When the harness loads this file, those commands materialize a tiny target graph, file-generation rule, or property assignment whose generated build files become the real subject of the test.

## Dependencies
- Included scripts/modules: `${CMAKE_CURRENT_LIST_DIR}/Common.cmake`.
- Local file references in the same test directory: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/Common.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/empty.c`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/generator.c`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/generatorlib.c`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/generatorobj.c`.
- Nearest harness file: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- Related same-directory fixtures/cases: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandGenerator-debug-build-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandGenerator-debug-clean-again-ninja-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandGenerator-debug-clean-ninja-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandGenerator-debug-generated-stdout.txt`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandGenerator-debug-in-release-graph-build-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandGenerator-debug-in-release-graph-generated-stdout.txt`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandGenerator-release-clean-build-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandGenerator-release-generated-stdout.txt`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandGenerator-release-in-debug-graph-generated-stdout.txt`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandGenerator-release-in-debug-graph-ninja-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandGenerator-release-ninja-check.cmake`.
- The script itself reaches into sibling artifacts such as `sources/cmake/Tests/RunCMake/NinjaMultiConfig/Common.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/empty.c`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/generator.c`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/generatorlib.c`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/generatorobj.c`.

## Risks
- Because the case is intentionally minimal, it may only cover the narrow path encoded here. Related behaviors can regress elsewhere if they do not produce the same generated-file shape or target graph.
- Configuration-dependent generator expressions make the case especially sensitive to single-config versus multi-config semantics and file naming.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`.
- Configured targets: `generator`, `generated`, `generatorlib`, `generatorobj`, `emptyobj`, `emptyobj2`.
- Generated outputs named in the script: `generated.c`, `include/genex/$<CONFIG>/genex_config.h`, `include/intdir/$<CONFIG>/intdir_config.h`.
- Paired artifacts available in the same directory: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandGenerator-debug-build-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandGenerator-debug-clean-again-ninja-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandGenerator-debug-clean-ninja-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandGenerator-debug-generated-stdout.txt`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandGenerator-debug-in-release-graph-build-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandGenerator-debug-in-release-graph-generated-stdout.txt`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandGenerator-release-clean-build-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandGenerator-release-generated-stdout.txt`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandGenerator-release-in-debug-graph-generated-stdout.txt`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandGenerator-release-in-debug-graph-ninja-check.cmake`.
