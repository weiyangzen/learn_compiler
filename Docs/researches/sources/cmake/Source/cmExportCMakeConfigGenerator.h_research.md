# Research: sources/cmake/Source/cmExportCMakeConfigGenerator.h

## Purpose
Declares the shared CMake-config export generator used for both build and install trees.

## Important APIs/data structures
- Inherits virtually from `cmExportFileGenerator`.
- Exposes toggles `SetExportOld` and `SetExportPackageDependencies`.
- Declares the common emission hooks for policy headers/footers, import target/property code, dependency discovery, file-set generation, and C++ module includes.
- Tracks required CMake version through `RequiredCMakeVersionMajor/Minor/Patch`.

## Control flow
- The header defines a template-method style API where subclasses provide target enumeration, per-config property collection, and file-set path resolution while the base handles shared script structure.
- `ExportOld` influences old-style link-interface emission; `ExportPackageDependencies` enables dependency bootstrap generation.

## Dependencies
- Depends on `cmExportFileGenerator`, `cmGeneratorExpression`, `cmStateTypes`, and `cm::string_view`.
- Forward declarations keep generator target and file-set dependencies mostly out of the header body.

## Integration points
- Shared by both build-tree and install-tree native CMake exporters.
- The required-version state is consumed when generating the policy/version preamble of final import files.

## Risks
- This class is a dense behavior hub; seemingly local changes can affect multiple export modes.
- The old-style export toggle (`ExportOld`) exists for compatibility and is a likely source of policy-sensitive regressions.

## Test/build signals
- The breadth of virtual hooks indicates that end-to-end export tests are more valuable than isolated unit tests.
- Version tracking and dependency export toggles are especially important compatibility surfaces.
