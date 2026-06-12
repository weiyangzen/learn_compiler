# Research: sources/cmake/Source/QtDialog/CMakeSetup.cxx

## Purpose
Implements `cmake-gui` process startup: CLI parsing, documentation handling, Qt application initialization, translation loading, and initial source/build/preset selection.

## Important APIs/Data Structures
- `main(int argc, char** argv)` is the primary entry point.
- Static documentation entries describe name, usage, and GUI-specific options.
- macOS helpers `cmOSXInstall(...)` and `cmAddPluginPath()` support command-line symlink installation and plugin discovery.

## Control Flow
Startup initializes stdio, command-line encoding, libuv, and CMake resource paths. It handles documentation requests before constructing a `QApplication`, then processes macOS install requests, enables Qt scaling where appropriate, and sets up translations and app metadata. After creating `CMakeSetupDialog`, it parses `-S`, `-B`, `--preset=`, and `--browse-manual`, or falls back to legacy single-path heuristics based on `CMakeCache.txt` or `CMakeLists.txt`. Control finally passes to `CMakeGUIExec`.

## Dependencies
- Uses Qt application, translation, icon, and plugin APIs.
- Uses `cmsys` encoding/CLI helpers and `cmSystemTools`, `cmDocumentation`, `cmVersion`, and `cmake`.
- Calls into `CMakeSetupDialog`, `CMakeGUIExec`, and `OpenReferenceManual`.

## Integration Points
This file bridges command-line invocation and the GUI subsystem. It decides the initial dialog state, integrates help/documentation behavior, and performs platform-specific application setup before the UI thread begins.

## Risks
It mixes legacy path inference with newer `-S/-B/--preset` semantics, so edge-case argument combinations are easy to mishandle. Startup order matters on macOS because plugin paths must be fixed before `QApplication` creation.

## Test/Build Signals
Built into `CMakeGUIMainLib`. Useful signals are CLI smoke tests for `--browse-manual`, documentation output, preset startup, relative/absolute path handling, and macOS symlink installation behavior.
