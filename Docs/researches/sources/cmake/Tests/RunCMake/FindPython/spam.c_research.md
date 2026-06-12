# Research: sources/cmake/Tests/RunCMake/FindPython/spam.c

## Purpose
This native source file is a small compile or runtime fixture used by the CMake tests. It provides a concrete translation unit so the surrounding test can validate include paths, link settings, framework layout, or language/module discovery.

## Important APIs/Data Structures
Functions exported or defined here include `spam_system`, `initspam2`, `PyInit_spam3`. Notable data structures or enums: `PyModuleDef`. Included headers reveal the external API surface: `Python.h`. Compile-time macros shape behavior: `Py_LIMITED_API`.

## Control Flow
The control flow is straightforward native code centered on `spam_system`, `initspam2`, `PyInit_spam3`. Initialization hooks register a Python extension module and dispatch later calls through method tables. The runtime path delegates observable behavior to a spawned shell command so the test can verify interpreter/module integration.

## Dependencies
The file depends on `Python.h`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with `FindPython*` component, ABI, virtualenv, and cross-compiling tests; peer fixtures such as `MultiplePackages.cmake`, `Python.cmake`, `Python2.cmake`, `Python2Module.cmake`.

## Risks
Key risks: spawning shell commands makes the fixture platform-sensitive and potentially noisy on unusual environments; the fixture is ABI-sensitive and depends on matching headers, libraries, and naming conventions.

## Test/Build Signals
Test and build signals: must compile successfully within its owning scenario; successful import/execution of the built Python module is part of validation.
