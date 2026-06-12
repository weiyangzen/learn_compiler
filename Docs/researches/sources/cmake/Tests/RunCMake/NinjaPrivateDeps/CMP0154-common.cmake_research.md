# Research: sources/cmake/Tests/RunCMake/NinjaPrivateDeps/CMP0154-common.cmake

## Purpose
This file defines the `CMP0154-common` CMake test case in the `NinjaPrivateDeps` suite. It configures a minimal project or target graph intended to exercise cmp0154 common, usually by emitting generator state that sibling check or output fixtures validate. The case body is 47 lines.

## Important APIs/Data Structures
- Defined helpers: function `copy_file`, function `hello_executable`.
- Dominant CMake commands: `set`, `enable_language`, `function`, `add_custom_command`, `endfunction`, `copy_file`, `add_library`, `target_sources`, `add_executable`, `target_link_libraries`.
- Declared build objects: targets `Hello_${name}`, `HelloLib_PrivateFileSet`, `HelloLib_PublicFileSet`, `HelloLib_EmptyFileSet`, `HelloLib_NoFileSet`; outputs `${CMAKE_BINARY_DIR}/${dest}`.
- Important state variables: `CMAKE_INTERMEDIATE_DIR_STRATEGY`.

## Control Flow
The case configures its behavior through the top-level sequence `set` -> `enable_language` -> `function` -> `add_custom_command` -> `endfunction` -> `copy_file` -> `add_library` -> `target_sources`. When the harness loads this file, those commands materialize a tiny target graph, file-generation rule, or property assignment whose generated build files become the real subject of the test.

## Dependencies
- Local file references in the same test directory: `sources/cmake/Tests/RunCMake/NinjaPrivateDeps/hello.cpp`, `sources/cmake/Tests/RunCMake/NinjaPrivateDeps/hello_lib.cpp`.
- Nearest harness file: `sources/cmake/Tests/RunCMake/NinjaPrivateDeps/RunCMakeTest.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/NinjaPrivateDeps/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- Explicit references from other listed files come from `sources/cmake/Tests/RunCMake/NinjaPrivateDeps/CMP0154-NEW.cmake`, `sources/cmake/Tests/RunCMake/NinjaPrivateDeps/CMP0154-OLD.cmake`.
- The script itself reaches into sibling artifacts such as `sources/cmake/Tests/RunCMake/NinjaPrivateDeps/hello.cpp`, `sources/cmake/Tests/RunCMake/NinjaPrivateDeps/hello_lib.cpp`.

## Risks
- Because the case is intentionally minimal, it may only cover the narrow path encoded here. Related behaviors can regress elsewhere if they do not produce the same generated-file shape or target graph.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/NinjaPrivateDeps/RunCMakeTest.cmake`.
- Configured targets: `Hello_${name}`, `HelloLib_PrivateFileSet`, `HelloLib_PublicFileSet`, `HelloLib_EmptyFileSet`, `HelloLib_NoFileSet`.
- Generated outputs named in the script: `${CMAKE_BINARY_DIR}/${dest}`.
