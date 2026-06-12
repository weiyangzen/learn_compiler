# Research: sources/cmake/Source/cmExportAndroidMKGenerator.h

## Purpose
Declares the abstract Android.mk export generator shared by build-tree and install-tree implementations.

## Important APIs/data structures
- Inherits virtually from `cmExportFileGenerator`.
- Defines `GenerateType` with `BUILD` and `INSTALL` variants.
- Declares `GenerateInterfaceProperties`, `GenerateImportFile`, `GenerateImportHeaderCode`, and `GenerateImportTargetCode`.
- Reuses `ImportPropertyMap` from the export framework.

## Control flow
- The header establishes the template-method split: the base class handles shared Android.mk formatting while subclasses supply tree-specific target enumeration and path setup.
- `GenerateImportTargetsConfig` and C++ module hooks are explicitly no-ops because Android.mk export does not use the CMake per-config import-file model.

## Dependencies
- Pulls in `cmExportFileGenerator`, `cmStateTypes`, and `cm::string_view`.
- Forward-declares `cmGeneratorTarget` to keep the interface lightweight.

## Integration points
- Sits between the generic export-property collector and the concrete build/install Android.mk generators.
- Its override of `GetImportPrefixWithSlash()` is what lets install-tree subclasses reuse generic install-prefix rewriting.

## Risks
- Because it intentionally disables per-config import hooks, subclasses must ensure Android.mk output still represents the necessary configuration semantics.
- Virtual inheritance means constructor/override interactions need to stay consistent with the other export base classes.

## Test/build signals
- The abstract interface strongly suggests coverage should happen through both concrete subclasses.
- The no-op C++ module methods are also a signal that Android.mk export currently opts out of module metadata generation.
