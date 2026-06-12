# Research: sources/cmake/Source/cmCPackPropertiesGenerator.h

## Purpose
Declares `cmCPackPropertiesGenerator`, a `cmScriptGenerator` specialization dedicated to generating CPack property scripts for installed files.

## Important APIs/Data Structures
- `class cmCPackPropertiesGenerator : public cmScriptGenerator`.
- Constructor taking `cmLocalGenerator*`, `cmInstalledFile const&`, and a configuration list.
- Overridden protected hook `GenerateScriptForConfig`.
- Stored members: `cmLocalGenerator* LG` and `cmInstalledFile const& InstalledFile`.

## Control Flow
- The class fits the standard `cmScriptGenerator` template: construction captures context, then the base class will call `GenerateScriptForConfig` for each requested configuration.
- Copy construction and copy assignment are deleted, signaling that the object is meant to be tied to live generator/install-file state rather than duplicated freely.

## Dependencies
- `cmScriptGenerator` base class.
- Forward declarations of `cmInstalledFile` and `cmLocalGenerator`.
- Standard stream and string/vector types for generated output.

## Integration Points
- Intended for the install/CPack generation pipeline where installed-file metadata needs to be rendered into a script.
- The `cmLocalGenerator` pointer gives access to configuration-specific expression evaluation context.

## Risks
- Stores a raw pointer and a reference, so lifetime must be managed externally by the generator pipeline.
- The header exposes only one extension point, which means all correctness depends on base-class orchestration and the implementation file’s formatting logic.

## Test/Build Signals
- Main build signal is successful compilation against `cmScriptGenerator` and `cmInstalledFile`.
- Runtime validation should focus on ensuring the base class actually invokes `GenerateScriptForConfig` under multi-config and single-config generation paths.
