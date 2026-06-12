# Research: sources/cmake/Source/CPack/cmCPackBundleGenerator.h

## Purpose
Declares the macOS bundle generator built on the drag-and-drop generator.

## Important APIs/Data Structures
- Overrides `InitializeInternal()`, `GetPackagingInstallPrefix()`, `PackageFiles()`, and `SupportsComponentInstallation()`.
- Declares bundle-specific helpers `ConstructBundle()` and `SignBundle()`.
- Stores `InstallPrefix` for the redirected bundle resource path.

## Control Flow
The header shows a narrow workflow: stage bundle resources, optionally sign, then package as a DMG.

## Dependencies
Inherits from `cmCPackDragNDropGenerator`, pulling in DMG-oriented behavior, while also including `cmCPackGenerator` for shared packaging contracts.

## Integration Points
Bridges generic CPack staging with macOS bundle layout and codesign integration.

## Risks
Bundle signing and resource placement are tightly coupled to macOS conventions; changing helper contracts here has immediate user-visible packaging effects.

## Test/Build Signals
Compile-time signal is limited. Functional testing on macOS is the meaningful validation path.
