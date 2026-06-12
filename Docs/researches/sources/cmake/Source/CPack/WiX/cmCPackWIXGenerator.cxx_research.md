# Research: sources/cmake/Source/CPack/WiX/cmCPackWIXGenerator.cxx

## Purpose
Implements the full CPack WiX packaging pipeline: configure WiX options, generate intermediate `.wxs/.wxi` sources, apply XML patches, and invoke WiX 3 or WiX 4 toolchains to build an MSI.

## Important APIs/Data Structures
- `PackageFiles()` delegates to `PackageFilesImpl()` and treats any global system-tool error as fatal.
- `InitializeWiXConfiguration()` normalizes core WiX options, default GUIDs, license material, UI references, extensions, XML namespaces, and patch files.
- `CreateWiXVariablesIncludeFile()`, `CreateWiXPropertiesIncludeFile()`, `CreateWiXProductFragmentIncludeFile()`, and `CreateWiXSourceFiles()` generate the staged WiX inputs.
- `PackageWithWix()` and `PackageWithWix3()` split WiX 4 `wix build` flow from WiX 3 `candle` + `light`.
- Path/id state is kept in `WixSources`, `PathToIdMap`, `IdAmbiguityCounter`, extension sets, namespace map, and `Patch`.

## Control Flow
Initialization forces `ONE_PACKAGE` component packaging and creates the patch manager. Packaging then loads `Internal/CPack/CPackWIX.cmake`, synthesizes missing product/upgrade GUIDs, chooses license/UI defaults, collects extensions and namespaces, and loads patch fragments. Source generation builds include files, directory/file/feature fragments, shortcut components, and a `main.wxs` file from a template. Final packaging shells out either to WiX 4’s unified build command or WiX 3’s compile/link pipeline.

## Dependencies
Depends on generic CPack component metadata, filesystem traversal APIs, cryptographic hashing for id generation, path conversion helpers, all specialized WiX writers, and the patch subsystem. Uses `cmSystemTools` heavily for shell-out, file naming, relative paths, and error handling.

## Integration Points
Consumes a large `CPACK_WIX_*` option surface for tools, GUIDs, cultures, install scope, template path, UI settings, extensions, custom flags, component-key registry path, source/object injection, and patch files. Produces intermediate WiX files in `CPackTopLevel` and final MSI output in `packageFileNames[0]`.

## Risks
This file concentrates most WiX policy. MSI identity, feature hierarchy, shortcut emission, and component ids can all shift based on options or install-scope changes. ID generation has ambiguity and length fallbacks that must stay stable for patching and upgrades. External tool invocation is version-sensitive and path-sensitive, especially under mixed Windows/Cygwin environments.

## Test/Build Signals
Strong build signal because almost every WiX helper is wired here. High-value tests are end-to-end MSI generation across WiX 3 and 4, per-user vs per-machine installs, patch fragment application, long/ambiguous path ids, and shortcut generation.
