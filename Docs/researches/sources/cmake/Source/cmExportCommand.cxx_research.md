# Research: sources/cmake/Source/cmExportCommand.cxx

## Purpose
Implements the `export()` command dispatcher and its submodes: `TARGETS`, `EXPORT`, `SETUP`, `PACKAGE`, `PACKAGE_INFO`, and `SBOM`.

## Important APIs/data structures
- Helper functions: `GetExportSet`, `AddExportGenerator`, `HandleTargetsMode`, `HandleExportMode`, `HandleSpecialExportMode`, `HandleSetupMode`, `HandlePackageMode`, and registry helpers.
- Uses specialized argument structs per subcommand with `cmArgumentParser`.
- Uses `cmSubcommandTable` for final dispatch.

## Control flow
- `TARGETS` validates explicit targets, file names, append behavior, policies, and chooses either Android.mk or CMake-config build exporters.
- `EXPORT` resolves a named export set, optionally accepts experimental package-dependency export, and creates a build-tree CMake-config exporter.
- `PACKAGE_INFO` and `SBOM` reuse the templated special-mode helper to build format-specific exporters; `SBOM` is additionally gated by `cmExperimental::Feature::GenerateSbom`.
- `SETUP` mutates export-set metadata for package dependencies and per-target XCFramework locations.
- `PACKAGE` writes the current build tree into the user package registry, with platform-specific registry/file backends and `CMP0090` policy handling.

## Dependencies
- Ties together nearly every exporter in this subset plus `cmExperimental`, `cmExecutionStatus`, `cmExportSet`, `cmGlobalGenerator`, `cmPackageInfoArguments`, and `cmSbomArguments`.

## Integration points
- This is the public command entry point used by the CMake language interpreter.
- Registers created build exporters with both the makefile and the global generator so later generation phases can emit files.
- Reads policies `CMP0103`, `CMP0208`, and `CMP0090`.

## Risks
- The command surface is policy- and feature-gated in several places; wrong precedence between unknown-argument handling and policies can change user-visible parsing.
- Registry writing is platform-specific and only lightly connected to the rest of the export pipeline.
- Append mode and reused file names can create subtle multi-command interactions.

## Test/build signals
- Each subcommand has distinct validation branches, making table-driven command tests appropriate.
- Experimental gating, policy behavior, and duplicate/export-file reuse are key compatibility scenarios.
