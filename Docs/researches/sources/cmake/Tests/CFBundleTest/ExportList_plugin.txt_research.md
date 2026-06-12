# Research: sources/cmake/Tests/CFBundleTest/ExportList_plugin.txt

## Purpose
This export list constrains which symbols the CFBundle plugin should expose, making linker/export behavior part of the test contract.

## Important APIs/Data Structures
The important data structure is the raw file content itself. Representative lines or payload fragments are `_NP_GetEntryPoints`, `_NP_Initialize`, `_NP_Shutdown`.

## Control Flow
There is no internal control flow. The surrounding build scripts treat the file as copied data, an export control list, or reference documentation that influences how targets are produced or interpreted.

## Dependencies
Dependencies are local to the matching test directory, especially `CMakeLists.txt`, `PluginConfig.cmake`, `README.txt`, `VerifyResult.cmake`, `np_macmain.cpp`, plus whichever CMake command reads or copies the file.

## Integration Points
Integration points are the CMake scripts or target properties that reference this file by path. Its significance comes from being consumed verbatim during packaging, verification, or documentation-driven inspection.

## Risks
Risk is mostly in path and content drift: if the file stops matching what the CMakeLists or verification script expects, the test can fail even though no compiled code changed.

## Test/Build Signals
Test/build signals are indirect and appear when copy steps, export filtering, or bundle layout verification succeed or fail. A broken fixture file usually causes missing artifacts or mismatched packaging behavior.
