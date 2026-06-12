# Research: sources/cmake/Modules/CMakeSwiftInformation.cmake

## Purpose
- Establishes Swift-specific compile, link, runtime-path, and archive rules after compiler identification, with separate behavior for modern split compilation versus older driver modes.

## Important APIs/Data Structures
- Defines core language variables such as output suffixes, include/library/framework flags, linker-wrapper flags, runtime-path flags, MSVC runtime mappings, and per-config flag initializers.
- `CMAKE_Swift_COMPILATION_MODE_DEFAULT` is derived from policy `CMP0157` and controls whether the module emits split-compilation rules or legacy compile-as-link-step rules.
- Important rule templates include `CMAKE_Swift_COMPILE_OBJECT`, `CMAKE_Swift_EMIT_MODULE`, `CMAKE_Swift_CREATE_SHARED_LIBRARY`, `CMAKE_Swift_LINK_EXECUTABLE`, `CMAKE_Swift_LINK_EXECUTABLE_WITH_EXPORTS`, and `CMAKE_Swift_CREATE_STATIC_LIBRARY`.

## Control Flow
- The module first sets the object suffix by platform, then loads optional compiler- and platform-specific Swift fragments.
- It computes SONAME and rpath flag forms from the target OS family, initializes optimization/debug flags, and mutates them differently for Xcode and for old-policy whole-module/incremental behavior.
- After obtaining a thread count from `cmake_host_system_information`, it selects one of two rule families: split-compilation rules when `CMP0157` is `NEW`, or legacy driver rules when not.

## Dependencies
- Depends on compiler- and platform-specific include fragments, `cmake_initialize_per_config_variable`, `cmake_host_system_information`, and policy state `CMP0157`.

## Integration Points
- Used by generators to materialize Swift compile and link commands and by mixed-language targets that need Swift’s linker preference metadata.
- The optional platform/compiler includes are the extension points for toolchain-specific adjustments.

## Risks
- Behavior changes materially with policy `CMP0157`; builds can shift between rule families without source changes.
- The module contains OS-specific flag logic inline, so new Swift driver conventions or platform variants may require source updates here.
- Legacy-mode rules intentionally make object compilation a no-op, which can surprise readers expecting C/C++-style separate object generation.

## Test/Build Signals
- Successful setup is indicated by populated `CMAKE_Swift_*` rule variables and `CMAKE_Swift_INFORMATION_LOADED`.
- Real validation occurs later when Swift targets compile, emit modules, archive static libraries, and link executables under the chosen rule family.
