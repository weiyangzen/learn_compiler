# Research: sources/cmake/Tests/RunCMake/XcodeProject/subproject_two_object_libs/CMakeLists.txt

## Purpose

This `CMakeLists.txt` file is a build fixture used by the surrounding `RunCMake` tests. Its purpose is to declare the minimal targets, source lists, and properties needed for the adjacent test cases to exercise generator behavior without depending on the larger project.

## Important APIs and Data Structures

Primary CMake commands/macros used here are `cmake_minimum_required`, `enable_language`, `project`, `set`, `if`, `endif`, `add_library`, `target_link_libraries`, `target_sources`. Named targets or case identifiers exposed by the file include `object_lib_dependency1`, `static_lib_dependency`, `object_lib_dependency2`, `shared_lib`.

## Control Flow

Control flow is declarative rather than procedural. CMake reads the file top to bottom, enables languages, declares targets, and attaches properties that the surrounding tests later observe through configuration, generated project files, or build outputs.

## Dependencies



## Integration Points

The file integrates into the CMake `XcodeProject` `RunCMake` regression suite rather than standing alone. Its integration path is indirect and file-based, with neighboring cases treating it as stable input or reference data.

## Risks

These tests are sensitive to generator-specific behavior, so seemingly small changes in emitted paths, project structure, policy defaults, or diagnostic wording can invalidate them. The directory-level coupling is high: renaming, moving, or changing nearby paired files without updating the harness will usually break the case.

## Test and Build Signals

Build and test signals are indirect: successful configure/generate, optional successful build or install, and successful comparison against companion `-check.cmake` or `-stdout/-stderr/-result` fixtures.
