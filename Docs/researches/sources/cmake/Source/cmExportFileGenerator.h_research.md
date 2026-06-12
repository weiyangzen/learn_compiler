# Research: sources/cmake/Source/cmExportFileGenerator.h

## Purpose
Declares the abstract base class for all export generators in this subset.

## Important APIs/data structures
- Public configuration API: `SetExportFile`, `GetMainExportFileName`, `SetNamespace`, `AddConfiguration`, `GenerateImportFile`.
- Protected hooks cover import-file emission, per-config generation, linked-target tracking, missing-target handling, diagnostics, export-info lookup, install-prefix rewriting, file-set paths, and C++ module side files.
- Stores shared mutable state: namespace, configuration list, file naming pieces, append mode, exported target set, missing targets, and external targets.

## Control flow
- The header encodes the overall template-method architecture for export generation.
- Concrete subclasses are responsible for tree-specific and format-specific decisions, while the base retains common state and helper services.

## Dependencies
- Depends on diagnostics, generator-expression types, message types, and `cm::string_view`.
- Uses forward declarations extensively to keep the core abstraction stable and lightweight.

## Integration points
- Direct parent of build-tree, install-tree, Android.mk, CMake-config, package-info, and SBOM generators.
- `ExternalTargets` and `MissingTargets` are intentionally shared state channels used by higher-level format generators.

## Risks
- This abstraction owns a large amount of shared mutable state; incorrect subclass sequencing can produce subtle export corruption.
- Several hooks are pure virtual, so any signature drift breaks many downstream generators at once.

## Test/build signals
- The class shape indicates that most meaningful testing must happen through concrete subclasses.
- Because it is the common contract, compile-time and linkage stability are especially important here.
