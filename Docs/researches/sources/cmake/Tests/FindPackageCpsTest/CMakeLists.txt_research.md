# Research: sources/cmake/Tests/FindPackageCpsTest/CMakeLists.txt

## Purpose
This file locates ${PACKAGE}, Sample, LongVersion, EmptyMarker and wires the result into the test build; defines build targets such as FindPackageCpsTest, defs-test-c, defs-test-cxx, defs-test.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, set, add_executable, function, if, message, endif, endfunction, get_target_property.
- Imported targets or namespaces referenced: Foo::PrefixTest, Foo::RelativeTest, Foo::Empty, Global::Target, defs::defs, RequiresTest::Indirect, RequiresTest::CompileOnly, RequiresTest::Other, RequiresTest::Private1, RequiresTest::Private2.
- Key CMake variables: CMAKE_CURRENT_BINARY_DIR, CMAKE_CURRENT_SOURCE_DIR, PACKAGE, VAR, OP, VALUE, WHAT, ${PACKAGE, TARGET, PROPERTY, actual, EXPECTED.
- Source/config inputs mentioned directly: FindPackageTest.cxx, STATIC defs-test-c.c, STATIC defs-test-cxx.cxx, STATIC defs-test-c.c defs-test-cxx.cxx, requires-test.cxx.

## Control Flow
- Starts by declaring the `FindPackageCpsTest` project context.
- Runs `find_package` for ${PACKAGE}, Sample, LongVersion, EmptyMarker, RootTest before consumers are declared.
- Creates targets in sequence: FindPackageCpsTest, defs-test-c, defs-test-cxx, defs-test, requires-test, requires-test-compile_only.

## Dependencies
- External package discovery depends on: ${PACKAGE}, Sample, LongVersion, EmptyMarker, RootTest, SortLib, SortFramework, Foo.
- Linked/imported targets include: Foo::PrefixTest, Foo::RelativeTest, Foo::Empty, Global::Target, defs::defs, RequiresTest::Indirect, RequiresTest::CompileOnly, RequiresTest::Other.
- Local file dependencies referenced from this script: FindPackageTest.cxx, STATIC defs-test-c.c, STATIC defs-test-cxx.cxx, STATIC defs-test-c.c defs-test-cxx.cxx, requires-test.cxx.

## Integration Points
- Sits inside a leaf test directory and is invoked by a parent `ctest --build-and-test` wrapper or by the test driver directly.
- Contributes mock package/module behavior for CMake`s `find_package` regression coverage.
- Adjacent source files are built into `FindPackageCpsTest` or sibling targets defined here.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.

## Test/Build Signals
- Configured under project declaration `FindPackageCpsTest`.
- Build targets declared: FindPackageCpsTest, defs-test-c, defs-test-cxx, defs-test, requires-test, requires-test-compile_only.
- Positive configuration requires `find_package` to resolve ${PACKAGE}, Sample, LongVersion, EmptyMarker, RootTest, SortLib.
