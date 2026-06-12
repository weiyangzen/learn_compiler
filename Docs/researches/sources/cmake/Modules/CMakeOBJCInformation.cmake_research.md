# Research: sources/cmake/Modules/CMakeOBJCInformation.cmake

## Purpose
This module constructs the default Objective-C compile, archive, shared-library, and executable link rules after compiler detection. It also loads compiler-, platform-, processor-, ABI-, and wrapper-specific overlays before freezing the final rule variables.

## Important APIs/data structures
Important variables include `CMAKE_OBJC_FLAGS[_<CONFIG>]`, `CMAKE_OBJC_STANDARD_LIBRARIES`, `CMAKE_OBJC_COMPILER_LAUNCHER`, `CMAKE_OBJC_LINKER_LAUNCHER`, `CMAKE_OBJC_CREATE_SHARED_LIBRARY`, `CMAKE_OBJC_CREATE_SHARED_MODULE`, `CMAKE_OBJC_ARCHIVE_CREATE`, `CMAKE_OBJC_ARCHIVE_APPEND`, `CMAKE_OBJC_ARCHIVE_FINISH`, `CMAKE_OBJC_COMPILE_OBJECT`, `CMAKE_OBJC_LINK_EXECUTABLE`, runtime/rpath flags such as `CMAKE_EXECUTABLE_RUNTIME_OBJC_FLAG`, and the sentinel `CMAKE_OBJC_INFORMATION_LOADED`.

## Control flow
The file starts from `CMakeLanguageInformation`, sets a default object extension and include flag, and then loads compiler-specific files plus platform-specific files keyed by compiler id, basename, and processor. If present, it includes wrapper-specific overlays and ABI files, applies user override modules, seeds flags from `OBJCFLAGS`, initializes per-config caches, imports compiler and linker launcher environment variables, and applies common platform flags. It then defines default shared-library, module, archive, compile, and link rule templates, fills Objective-C-specific runtime flag fallbacks from generic shared-library flags, and marks the language as using linker information.

## Dependencies
Dependencies include `CMakeLanguageInformation`, optional `Compiler/<ID>-OBJC`, optional `Platform/...-OBJC` files, `CMakeCommonLanguageInclude`, user override files, and earlier compiler-detection output such as compiler id, basename, ABI files, and pointer size.

## Integration points
Generators rely on these rule variables to emit build commands for Objective-C sources and targets. The module also integrates with wrapper logic and ABI probing, allowing platform or wrapper files to specialize the generic command templates before they are used by target generation.

## Risks
The layered fallback chain can obscure which platform file actually won, especially when basename-based and compiler-id-based includes coexist. Because many variables are overrideable, a stale override or wrapper file can silently change emitted command templates in ways that only appear once a target is compiled or linked.

## Test/build signals
Successful configuration leaves a full set of `CMAKE_OBJC_*` rule variables and per-config flag caches. Typical failures are delayed until build time, where incorrect `-x objective-c` rules, missing runtime flags, or wrong platform overrides surface as compile or link errors.
