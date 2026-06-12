# Research: sources/cmake/Tests/FindJNI/AWT/CMakeLists.txt

## Purpose
This file locates JNI, Java and wires the result into the test build; defines build targets such as AWTTgt, AWTVar.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, find_package, add_library, target_link_libraries, target_include_directories, enable_testing, foreach, add_test, set_tests_properties.
- Imported targets or namespaces referenced: JNI::AWT.
- Key CMake variables: JNI_INCLUDE_DIRS, JNI_LIBRARIES, test, Java_JAVAC_EXECUTABLE, TestAWT_SOURCE_DIR, CMAKE_COMMAND, Java_JAVA_EXECUTABLE.
- Source/config inputs mentioned directly: MODULE awt.cxx.

## Control Flow
- Starts by declaring the `TestAWT` project context.
- Runs `find_package` for JNI, Java before consumers are declared.
- Creates targets in sequence: AWTTgt, AWTVar.
- Registers test entry points: Compile${test}, Remove${test}, ${test}.

## Dependencies
- External package discovery depends on: JNI, Java.
- Linked/imported targets include: JNI::AWT.
- Local file dependencies referenced from this script: MODULE awt.cxx.

## Integration Points
- CTest consumes the registered tests (`Compile${test}` and peers) as the observable pass/fail integration point.
- Adjacent source files are built into `AWTTgt` or sibling targets defined here.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.

## Test/Build Signals
- Configured under project declaration `TestAWT`.
- Test registrations present: Compile${test}, Remove${test}, ${test}.
- Build targets declared: AWTTgt, AWTVar.
- Positive configuration requires `find_package` to resolve JNI, Java.
