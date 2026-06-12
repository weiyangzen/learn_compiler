# Research: sources/cmake/Tests/BundleUtilities/bundleutils.cmake

## Purpose
This helper script stages an application and module into a test directory, runs `fixup_bundle`, and verifies the relocated binary executes successfully.

## Important APIs/Data Structures
Important commands/data structures are `message` (8), `get_filename_component` (4), `set` (3), `file` (2), `configure_file` (2), `function` (1), `endfunction` (1), `include` (1). Parsed targets or first-argument target references include No explicit targets parsed from the file.

## Control Flow
Control flow is expressed through declarative target definitions plus `if`/`elseif`/`else`, property queries, and custom commands. The script configures targets and then uses checks or generated outputs to turn configuration/build behavior into a test oracle.

## Dependencies
Dependencies stay local to the listed subset: this file refers to nearby sources such as `CMakeLists.txt`, `framework.cpp`, `framework.h`, `module.cpp`, `module.h`, `shared.cpp`, `shared.h`, `shared2.cpp`, `shared2.h`, `testbundleutils1.cpp`, built-in CMake modules, and generator/toolchain variables supplied by the test harness.

## Integration Points
Integration points are CTest/CMake test drivers, generator-specific behavior, and neighboring source files compiled or copied by the configured targets. The file’s main value is in how it wires those pieces together into an observable build outcome.

## Risks
Primary risks are generator-conditional branches that diverge over time, path assumptions in custom commands, and assertions that depend on platform-specific layouts or target property semantics. Because many checks are string-based, small output-layout changes can break the test even when core functionality still works.

## Test/Build Signals
Test/build signals are explicit in the script: `message(SEND_ERROR)`/`message(FATAL_ERROR)`, target-property assertions, successful custom command execution, and expected outputs in the build tree. When this file is healthy, the related CTest case should configure, build, and validate without extra manual steps.
