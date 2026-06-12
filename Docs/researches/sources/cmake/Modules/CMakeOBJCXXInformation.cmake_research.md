# Research: sources/cmake/Modules/CMakeOBJCXXInformation.cmake

## Purpose
This module defines the default Objective-C++ compile, archive, shared-library, and executable link rules once the compiler has been detected. It mirrors the Objective-C information file but targets `.mm`/Objective-C++ semantics and C++-style compiler naming.

## Important APIs/data structures
Important variables are `CMAKE_OBJCXX_FLAGS[_<CONFIG>]`, `CMAKE_OBJCXX_STANDARD_LIBRARIES`, `CMAKE_OBJCXX_COMPILER_LAUNCHER`, `CMAKE_OBJCXX_LINKER_LAUNCHER`, `CMAKE_OBJCXX_CREATE_SHARED_LIBRARY`, `CMAKE_OBJCXX_CREATE_SHARED_MODULE`, `CMAKE_OBJCXX_ARCHIVE_CREATE`, `CMAKE_OBJCXX_ARCHIVE_APPEND`, `CMAKE_OBJCXX_ARCHIVE_FINISH`, `CMAKE_OBJCXX_COMPILE_OBJECT`, `CMAKE_OBJCXX_LINK_EXECUTABLE`, and the sentinel `CMAKE_OBJCXX_INFORMATION_LOADED`.

## Control flow
The file includes `CMakeLanguageInformation`, sets a default object extension, and loads compiler-, platform-, processor-, and wrapper-specific include files based on compiler id, basename, and processor. If ABI files are available it includes them, then applies user override modules, seeds initial flags from `OBJCXXFLAGS`, initializes per-config cache variables, imports compiler and linker launchers from the environment, and applies common platform flags. Finally it defines default shared-library, module, archive, compile, and executable link command templates and marks Objective-C++ as using linker information.

## Dependencies
Dependencies include `CMakeLanguageInformation`, optional `Compiler/<ID>-OBJCXX`, optional `Platform/...-OBJCXX` files, `CMakeCommonLanguageInclude`, and compiler-detection outputs like compiler id, ABI file lists, and pointer size. Like the Objective-C version, it also supports user override files and wrapper-specific overlays.

## Integration points
Generators consume the emitted rule variables to build Objective-C++ targets. The module also bridges ABI probing, wrapper-specific behavior, and generic platform flags into the final commands used for compilation and linking.

## Risks
The fallback chain from compiler-id-specific to basename-specific platform files can make it hard to reason about which rules are active, especially when wrappers are involved. Since the compile rule hard-codes `-x objective-c++`, incompatibilities with unusual front ends or wrappers will only appear when a target is built.

## Test/build signals
Success is reflected by populated `CMAKE_OBJCXX_*` rule variables and initialized per-config flags in the cache. Problems tend to surface during actual compile or link steps, where incorrect Objective-C++ command templates or missing platform overrides produce build failures.
