# Research: sources/cmake/Tests/Framework/CMakeLists.txt

## Purpose
This file defines build targets such as foo, bar, fooStatic, barStatic.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, add_library, set_property, set, set_target_properties, add_executable, target_link_libraries, install, add_custom_command.
- Key CMake variables: foo_ver, CMAKE_COMMAND, CMAKE_CURRENT_BINARY_DIR, ExternalFramework_INSTALL_DIR, CMAKE_CURRENT_SOURCE_DIR.
- Source/config inputs mentioned directly: foo.cxx, foo.h, foo2.h, fooPublic.h, fooPrivate.h, fooNeither.h, fooBoth.h, fooDeepPublic.h, bar.cxx, SHARED space.c, use_space.c, useExternal.c.

## Control Flow
- Starts by declaring the `Framework` project context.
- Creates targets in sequence: foo, bar, fooStatic, barStatic, space, use_space.

## Dependencies
- Local file dependencies referenced from this script: foo.cxx, foo.h, foo2.h, fooPublic.h, fooPrivate.h, fooNeither.h, fooBoth.h, fooDeepPublic.h, bar.cxx, SHARED space.c.

## Integration Points
- Adjacent source files are built into `foo` or sibling targets defined here.

## Risks
- The main risk is silent drift in CMake behavior if command ordering, variable names, or imported target conventions change upstream.

## Test/Build Signals
- Configured under project declaration `Framework`.
- Build targets declared: foo, bar, fooStatic, barStatic, space, use_space, useExternal.
