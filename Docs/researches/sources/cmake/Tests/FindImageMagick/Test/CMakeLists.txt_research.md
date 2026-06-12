# Research: sources/cmake/Tests/FindImageMagick/Test/CMakeLists.txt

## Purpose
This file locates ImageMagick and wires the result into the test build; defines build targets such as test_magick++, test_magick_wand.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, include, find_package, add_executable, target_link_libraries, target_compile_definitions, add_test, if, endif.
- Imported targets or namespaces referenced: ImageMagick::Magick, ImageMagick::MagickWand.
- Key CMake variables: ImageMagick_VERSION.
- Source/config inputs mentioned directly: main_magick++.cxx, main_magick_wand.c.

## Control Flow
- Starts by declaring the `FindImageMagick C CXX` project context.
- Enables CTest integration so the targets can be exercised as tests.
- Runs `find_package` for ImageMagick before consumers are declared.
- Creates targets in sequence: test_magick++, test_magick_wand.
- Registers test entry points: test_magick++, test_magick_wand.

## Dependencies
- External package discovery depends on: ImageMagick.
- Linked/imported targets include: ImageMagick::Magick, ImageMagick::MagickWand.
- Local file dependencies referenced from this script: main_magick++.cxx, main_magick_wand.c.
- CTest is part of the build flow for running the resulting checks.

## Integration Points
- Sits inside a leaf test directory and is invoked by a parent `ctest --build-and-test` wrapper or by the test driver directly.
- CTest consumes the registered tests (`test_magick++` and peers) as the observable pass/fail integration point.
- Adjacent source files are built into `test_magick++` or sibling targets defined here.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.

## Test/Build Signals
- Configured under project declaration `FindImageMagick C CXX`.
- Test registrations present: test_magick++, test_magick_wand.
- Build targets declared: test_magick++, test_magick_wand.
- Positive configuration requires `find_package` to resolve ImageMagick.
