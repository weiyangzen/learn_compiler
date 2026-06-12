# Research: sources/cmake/Tests/FindJNI/JVM/CMakeLists.txt

## Purpose
This file locates JNI, Java and wires the result into the test build; defines build targets such as JVMTgt, JVMVar.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, find_package, add_library, target_link_libraries, target_include_directories, enable_testing, foreach, add_test, set_tests_properties.
- Imported targets or namespaces referenced: JNI::JVM.
- Key CMake variables: JNI_INCLUDE_DIRS, JNI_LIBRARIES, test, Java_JAVAC_EXECUTABLE, TestJVM_SOURCE_DIR, CMAKE_COMMAND, Java_JAVA_EXECUTABLE.
- Source/config inputs mentioned directly: MODULE jvm.cxx.

## Control Flow
- Starts by declaring the `TestJVM` project context.
- Runs `find_package` for JNI, Java before consumers are declared.
- Creates targets in sequence: JVMTgt, JVMVar.
- Registers test entry points: Compile${test}, Remove${test}, ${test}.

## Dependencies
- External package discovery depends on: JNI, Java.
- Linked/imported targets include: JNI::JVM.
- Local file dependencies referenced from this script: MODULE jvm.cxx.

## Integration Points
- CTest consumes the registered tests (`Compile${test}` and peers) as the observable pass/fail integration point.
- Adjacent source files are built into `JVMTgt` or sibling targets defined here.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.

## Test/Build Signals
- Configured under project declaration `TestJVM`.
- Test registrations present: Compile${test}, Remove${test}, ${test}.
- Build targets declared: JVMTgt, JVMVar.
- Positive configuration requires `find_package` to resolve JNI, Java.
