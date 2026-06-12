# Research: sources/cmake/Tests/FindJNI/Minimal/CMakeLists.txt

## Purpose
This file locates JNI, Java and wires the result into the test build; defines build targets such as MinimalTgt, MinimalVar.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, set, find_package, if, endif, add_library, target_link_libraries, target_include_directories, enable_testing.
- Imported targets or namespaces referenced: JNI::JNI.
- Key CMake variables: JNI_INCLUDE_DIRS, JNI_LIBRARIES, test, Java_JAVAC_EXECUTABLE, TestMinimal_SOURCE_DIR, CMAKE_COMMAND, Java_JAVA_EXECUTABLE, enable_native_access.
- Source/config inputs mentioned directly: MODULE minimal.cxx.

## Control Flow
- Starts by declaring the `TestMinimal` project context.
- Runs `find_package` for JNI, Java before consumers are declared.
- Creates targets in sequence: MinimalTgt, MinimalVar.
- Registers test entry points: Compile${test}, Remove${test}, ${test}.

## Dependencies
- External package discovery depends on: JNI, Java.
- Linked/imported targets include: JNI::JNI.
- Local file dependencies referenced from this script: MODULE minimal.cxx.

## Integration Points
- CTest consumes the registered tests (`Compile${test}` and peers) as the observable pass/fail integration point.
- Adjacent source files are built into `MinimalTgt` or sibling targets defined here.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.

## Test/Build Signals
- Configured under project declaration `TestMinimal`.
- Test registrations present: Compile${test}, Remove${test}, ${test}.
- Build targets declared: MinimalTgt, MinimalVar.
- Positive configuration requires `find_package` to resolve JNI, Java.
