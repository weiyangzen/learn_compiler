# Research: sources/cmake/Source/cmComputeLinkInformation.cxx

## Purpose
Builds the final link-information model for a target and configuration. The file takes ordered `LinkEntry` records from `cmComputeLinkDepends`, translates them into linker-facing items, computes search paths and runtime paths, resolves platform-specific linking rules, and exposes the results through getters consumed by generators.

## Important APIs And Data Structures
`cmComputeLinkInformation::Compute()` is the main workflow. Output state is split across `Items`, `Directories`, `Depends`, `FrameworkPaths`, `XcFrameworkHeaderPaths`, `RuntimeSearchPath`, `SharedLibrariesLinked`, `ExternalObjectTargets`, and `RuntimeDLLs`. `Item` stores the emitted token plus path/non-path classification, target/object metadata, and an optional `FeatureDescriptor`. `FeatureDescriptor`, `LibraryFeatureDescriptor`, and `GroupFeatureDescriptor` model `$<LINK_LIBRARY>` and `$<LINK_GROUP>` expansions, including optional prefixes and suffixes around runs of items.

Ordering helpers such as `OrderLinkerSearchPath`, `OrderDependentRPath`, and `OrderRuntimeSearchPath` are key data structures: they centralize deconflicted path ordering for link search paths, dependent-library lookup paths, and runtime search paths.

## Control Flow
The constructor performs most environment setup. It identifies the link language, loads linker flags and rpath flags, seeds built-in feature descriptors, configures framework support, chooses a shared-dependency handling mode, imports user link directories, and loads implicit toolchain link directories and libraries. `Compute()` then validates the target kind and link language, selects `LINK_LIBRARIES_STRATEGY`, runs `cmComputeLinkDepends`, walks each returned `LinkEntry`, emits group prefixes/suffixes, lazily resolves custom library features, and dispatches each item through `AddItem()` or `AddSharedDepItem()`.

`AddItem()` is the main translation switch. It distinguishes CMake targets, imported frameworks/xcframeworks, full paths, directories, object files, raw linker flags, and bare library names. Supporting helpers adjust link mode (`SetCurrentLinkType()`), decide between full paths and `-l` style items, add runtime-search contributions, collect runtime DLL dependencies on DLL platforms, and normalize special cases such as shared libraries without SONAMEs. After explicit items are processed, `AddImplicitLinkInfo()` appends implicit runtime libraries and directories for non-linker languages, and `AddExternalObjectTargets()` records object-library producers referenced through `$<TARGET_OBJECTS>`.

## Dependencies
This file depends heavily on `cmComputeLinkDepends`, `cmGeneratorTarget`, `cmOrderDirectories`, `cmGlobalGenerator`, `cmPlaceholderExpander`, `cmXcFramework`, `cmSystemTools`, `cmState`, and `cmMakefile`. It also consumes many cache/variable contracts such as `CMAKE_<LANG>_LINK_LIBRARY_FLAG`, `CMAKE_<LANG>_IMPLICIT_LINK_LIBRARIES`, `CMAKE_LINK_LIBRARY_USING_<feature>`, `CMAKE_LINK_GROUP_USING_<feature>`, and platform rpath variables.

## Integration Points
It is the bridge between abstract dependency ordering and concrete generator output. Generators query this object for link items, ordered directories, framework paths, runtime search paths, rpath strings, link dependencies, runtime DLLs, and external object targets. Upstream target properties like `LINK_LIBRARIES_STRATEGY`, `LINK_SEARCH_START_STATIC`, `BUILD_RPATH_USE_ORIGIN`, `INSTALL_RPATH_USE_LINK_PATH`, `LINK_DEPENDS_NO_SHARED`, and Apple/Xcode import details directly shape the computed result.

## Risks
Platform conditionals are dense and behaviorally significant: AIX, HP-UX, Apple frameworks, xcframeworks, import libraries, and SONAME-less shared objects all have separate paths. Feature parsing is strict and fails hard on malformed variable definitions. The code intentionally mixes path-ordering, runtime-path policy, and link-item formatting, so seemingly small changes can alter both build-time and install-time loader behavior. `CheckImplicitDirItem()` currently short-circuits to `false`, which signals either a deliberate no-op or legacy behavior that could surprise maintainers expecting path elision.

## Test/Build Signals
Build-time signals are strong because this file touches many generator and target APIs. Runtime safety comes from fatal diagnostics for unsupported or malformed link features, unparseable framework paths, and unknown `LINK_LIBRARIES_STRATEGY` values. Debuggability is indirect but substantial: `cmComputeLinkDepends` can dump its ordering state, and this file preserves rich output state that generators or tests can inspect for paths, emitted items, and rpath strings.
