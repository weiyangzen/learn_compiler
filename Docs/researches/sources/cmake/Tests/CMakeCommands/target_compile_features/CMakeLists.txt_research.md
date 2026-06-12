# Research: sources/cmake/Tests/CMakeCommands/target_compile_features/CMakeLists.txt

## Purpose
This `CMakeLists.txt` defines the test fixture for its directory and encodes the behavior that the CMake test suite is trying to validate.

## Important APIs/Data Structures
Important commands/data structures are `add_executable` (8), `target_compile_features` (8), `if` (4), `add_library` (4), `target_link_libraries` (4), `endif` (4), `cmake_minimum_required` (1), `project` (1). Parsed targets or first-argument target references include `c_target_compile_features_specific`, `c_lib_restrict_specific`, `c_restrict_user_specific`, `c_target_compile_features_meta`, `c_lib_restrict_meta`, `c_restrict_user_meta`, `cxx_target_compile_features_specific`, `cxx_lib_auto_type_specific`.

## Control Flow
Control flow is expressed through declarative target definitions plus `if`/`elseif`/`else`, property queries, and custom commands. The script configures targets and then uses checks or generated outputs to turn configuration/build behavior into a test oracle.

## Dependencies
Dependencies stay local to the listed subset: this file refers to nearby sources such as `lib_auto_type.cpp`, `lib_auto_type.h`, `lib_restrict.c`, `lib_restrict.h`, `lib_user.cpp`, `main.c`, `main.cpp`, `restrict_user.c`, built-in CMake modules, and generator/toolchain variables supplied by the test harness.

## Integration Points
Integration points are CTest/CMake test drivers, generator-specific behavior, and neighboring source files compiled or copied by the configured targets. The file’s main value is in how it wires those pieces together into an observable build outcome.

## Risks
Primary risks are generator-conditional branches that diverge over time, path assumptions in custom commands, and assertions that depend on platform-specific layouts or target property semantics. Because many checks are string-based, small output-layout changes can break the test even when core functionality still works.

## Test/Build Signals
Test/build signals are explicit in the script: `message(SEND_ERROR)`/`message(FATAL_ERROR)`, target-property assertions, successful custom command execution, and expected outputs in the build tree. When this file is healthy, the related CTest case should configure, build, and validate without extra manual steps.
