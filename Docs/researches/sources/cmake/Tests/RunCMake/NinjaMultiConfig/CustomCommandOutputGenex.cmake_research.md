# Research: sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandOutputGenex.cmake

## Purpose
This file defines the `CustomCommandOutputGenex` CMake test case in the `NinjaMultiConfig` suite. It configures a minimal project or target graph intended to exercise custom command output genex, usually by emitting generator state that sibling check or output fixtures validate. The case body is 211 lines.

## Important APIs/Data Structures
- Dominant CMake commands: `set`, `enable_language`, `add_executable`, `add_custom_command`, `foreach`, `set_property`, `add_custom_target`, `endforeach`.
- Declared build objects: targets `echo`, `${case}`, `echo_dbg`, `echo_dbgx`, `echo_depend_target`, `echo_target_raw`, `echo_target_genex`, `echo_target_genex_out`; outputs `echo_raw_$<CONFIG>.txt`, `echo_genex_$<IF:$<CONFIG:Debug>,Debug,$<IF:$<CONFIG:Release>,Release,$<IF:$<CONFIG:MinSizeRel>,MinSizeRel,RelWithDebInfo>>>.txt`, `echo_genex_out_$<CONFIG>.txt`, `depend_$<CONFIG>.txt`, `echo_depend_$<CONFIG>.txt`, `echo_depend_out_$<CONFIG>.txt`, `echo_depend_cmd_$<CONFIG>.txt`, `depend_echo_raw_$<CONFIG>.txt`.
- Important state variables: `CMAKE_INTERMEDIATE_DIR_STRATEGY`.

## Control Flow
The case configures its behavior through the top-level sequence `set` -> `enable_language` -> `add_executable` -> `add_custom_command` -> `foreach` -> `set_property` -> `add_custom_target` -> `endforeach`. When the harness loads this file, those commands materialize a tiny target graph, file-generation rule, or property assignment whose generated build files become the real subject of the test.

## Dependencies
- Local file references in the same test directory: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/echo.c`.
- Nearest harness file: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- Related same-directory fixtures/cases: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandOutputGenex-depend_echo_genex-debug-in-release-graph-ninja-stdout.txt`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandOutputGenex-depend_echo_genex-debug-ninja-stdout.txt`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandOutputGenex-depend_echo_genex_cmd-debug-in-release-graph-ninja-stdout.txt`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandOutputGenex-depend_echo_genex_cmd-debug-ninja-stdout.txt`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandOutputGenex-depend_echo_genex_out-debug-in-release-graph-ninja-stdout.txt`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandOutputGenex-depend_echo_genex_out-debug-ninja-stdout.txt`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandOutputGenex-depend_echo_raw-debug-in-release-graph-ninja-stdout.txt`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandOutputGenex-depend_echo_raw-debug-ninja-stdout.txt`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandOutputGenex-echo_dbg-debug-in-release-graph-ninja-stdout.txt`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandOutputGenex-echo_dbg-debug-ninja-stdout.txt`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandOutputGenex-echo_dbg-release-ninja-stdout.txt`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandOutputGenex-echo_dbgx-debug-in-release-graph-ninja-stdout.txt`.
- The script itself reaches into sibling artifacts such as `sources/cmake/Tests/RunCMake/NinjaMultiConfig/echo.c`.

## Risks
- Because the case is intentionally minimal, it may only cover the narrow path encoded here. Related behaviors can regress elsewhere if they do not produce the same generated-file shape or target graph.
- Configuration-dependent generator expressions make the case especially sensitive to single-config versus multi-config semantics and file naming.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`.
- Configured targets: `echo`, `${case}`, `echo_dbg`, `echo_dbgx`, `echo_depend_target`, `echo_target_raw`, `echo_target_genex`, `echo_target_genex_out`, `echo_target_depend`, `echo_target_depend_out`.
- Generated outputs named in the script: `echo_raw_$<CONFIG>.txt`, `echo_genex_$<IF:$<CONFIG:Debug>,Debug,$<IF:$<CONFIG:Release>,Release,$<IF:$<CONFIG:MinSizeRel>,MinSizeRel,RelWithDebInfo>>>.txt`, `echo_genex_out_$<CONFIG>.txt`, `depend_$<CONFIG>.txt`, `echo_depend_$<CONFIG>.txt`, `echo_depend_out_$<CONFIG>.txt`, `echo_depend_cmd_$<CONFIG>.txt`, `depend_echo_raw_$<CONFIG>.txt`, `depend_echo_genex_$<CONFIG>.txt`, `depend_echo_genex_out_$<CONFIG>.txt`.
- Paired artifacts available in the same directory: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandOutputGenex-depend_echo_genex-debug-in-release-graph-ninja-stdout.txt`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandOutputGenex-depend_echo_genex-debug-ninja-stdout.txt`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandOutputGenex-depend_echo_genex_cmd-debug-in-release-graph-ninja-stdout.txt`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandOutputGenex-depend_echo_genex_cmd-debug-ninja-stdout.txt`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandOutputGenex-depend_echo_genex_out-debug-in-release-graph-ninja-stdout.txt`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandOutputGenex-depend_echo_genex_out-debug-ninja-stdout.txt`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandOutputGenex-depend_echo_raw-debug-in-release-graph-ninja-stdout.txt`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandOutputGenex-depend_echo_raw-debug-ninja-stdout.txt`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandOutputGenex-echo_dbg-debug-in-release-graph-ninja-stdout.txt`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandOutputGenex-echo_dbg-debug-ninja-stdout.txt`.
