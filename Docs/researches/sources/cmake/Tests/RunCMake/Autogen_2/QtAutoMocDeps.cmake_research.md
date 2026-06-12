# Research: sources/cmake/Tests/RunCMake/Autogen_2/QtAutoMocDeps.cmake

## Purpose

`QtAutoMocDeps.cmake` defines a focused `RunCMake` scenario in the `RunCMake/Autogen_2` test family. It encodes the configure/build expectations, policy settings, and helper invocations needed to verify one edge case of CMake behavior over roughly 25 source lines.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `set()`, `enable_language()`, `find_package()`, `add_library()`, `add_executable()`, `target_link_libraries()`, `if()`, `qt5_wrap_ui()`, `else()`, `qt_wrap_ui()`, `endif()`, `target_include_directories()`. Local integration is expressed through referenced sibling inputs such as `sources/cmake/Tests/RunCMake/Autogen_2/MyWindow.cpp`, `sources/cmake/Tests/RunCMake/Autogen_2/MyWindow.h`, `sources/cmake/Tests/RunCMake/Autogen_2/app.cpp`, `sources/cmake/Tests/RunCMake/Autogen_2/app_qt.cpp`, `sources/cmake/Tests/RunCMake/Autogen_2/simple_lib.cpp`. Important literal parameters include `${CMAKE_BINARY_DIR}`, which shape the specific test configuration.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `set()`, `enable_language()`, `find_package()`, `add_library()`, `add_executable()`, `target_link_libraries()`, `if()`, `qt5_wrap_ui()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

It participates in the `RunCMake` driver rooted at `sources/cmake/Tests/RunCMake/Autogen_2/RunCMakeTest.cmake`. The script refers directly to nearby assigned inputs such as `sources/cmake/Tests/RunCMake/Autogen_2/MyWindow.cpp`, `sources/cmake/Tests/RunCMake/Autogen_2/MyWindow.h`, `sources/cmake/Tests/RunCMake/Autogen_2/app.cpp`, `sources/cmake/Tests/RunCMake/Autogen_2/app_qt.cpp`, `sources/cmake/Tests/RunCMake/Autogen_2/simple_lib.cpp`. Its main concrete dependencies are the sibling fixture files it configures: `CMakeLists.txt`, `MyWindow.cpp`, `MyWindow.h`, `QtAutoMocDeps-stderr.txt`, `RunCMakeTest.cmake`, `app.cpp`, `app_qt.cpp`, `simple_lib.cpp`. External tool dependencies are CMake itself plus whatever platform/compiler SDKs the scenario intentionally probes.

## Integration Points

The file integrates into the `RunCMake/Autogen_2` test lane under `sources/cmake/Tests/RunCMake/Autogen_2`. It is wired into configuration by `sources/cmake/Tests/RunCMake/Autogen_2/CMakeLists.txt`. Behavior is validated through the `RunCMake` script `sources/cmake/Tests/RunCMake/Autogen_2/RunCMakeTest.cmake`.

## Risks

The main risk is false confidence in the scenario setup: small changes to policy defaults, platform variables, expected diagnostics, or helper-command ordering can make the test pass while no longer exercising the intended CMake edge case.

## Test/Build Signals

The strongest validation signal is the `RunCMake` harness in `sources/cmake/Tests/RunCMake/Autogen_2/RunCMakeTest.cmake`. Relevant signals are configure-time success/failure, expected diagnostics, and whether the build graph or platform probe matches the scenario encoded by the test.
