# Research: sources/cmake/Tests/CMakeCommands/target_link_libraries/cmp0022/CMakeLists.txt

## Purpose
This `CMakeLists.txt` defines the test fixture for its directory and encodes the behavior that the CMake test suite is trying to validate.

## Important APIs/Data Structures
Important commands/data structures are `target_link_libraries` (10), `add_library` (8), `assert_property` (8), `set` (4), `generate_export_header` (4), `add_executable` (3), `if` (3), `endif` (3). Parsed targets or first-argument target references include `cmp0022lib`, `cmp0022ifacelib`, `cmp0022exe`, `staticlib1`, `staticlib2`, `staticlib2iface1`, `staticlib2iface2`, `staticlib_exe`.

## Control Flow
Control flow is expressed through declarative target definitions plus `if`/`elseif`/`else`, property queries, and custom commands. The script configures targets and then uses checks or generated outputs to turn configuration/build behavior into a test oracle.

## Dependencies
Dependencies stay local to the listed subset: this file refers to nearby sources such as `cmp0022exe.cpp`, `cmp0022ifacelib.cpp`, `cmp0022ifacelib.h`, `cmp0022lib.cpp`, `cmp0022lib.h`, `onlyplainlib1.cpp`, `onlyplainlib1.h`, `onlyplainlib2.cpp`, `onlyplainlib2.h`, `onlyplainlib_user.cpp`, built-in CMake modules, and generator/toolchain variables supplied by the test harness.

## Integration Points
Integration points are CTest/CMake test drivers, generator-specific behavior, and neighboring source files compiled or copied by the configured targets. The file’s main value is in how it wires those pieces together into an observable build outcome.

## Risks
Primary risks are generator-conditional branches that diverge over time, path assumptions in custom commands, and assertions that depend on platform-specific layouts or target property semantics. Because many checks are string-based, small output-layout changes can break the test even when core functionality still works.

## Test/Build Signals
Test/build signals are explicit in the script: `message(SEND_ERROR)`/`message(FATAL_ERROR)`, target-property assertions, successful custom command execution, and expected outputs in the build tree. When this file is healthy, the related CTest case should configure, build, and validate without extra manual steps.
