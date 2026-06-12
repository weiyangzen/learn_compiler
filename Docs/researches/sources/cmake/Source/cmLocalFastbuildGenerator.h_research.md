# Research: sources/cmake/Source/cmLocalFastbuildGenerator.h

## Purpose

This header declares `cmLocalFastbuildGenerator`, the FASTBuild-specific local generator derived from `cmLocalCommonGenerator`.

## Important APIs and Data Structures

- `class cmLocalFastbuildGenerator : public cmLocalCommonGenerator`
- Public interface:
  - constructor
  - `Generate()` override
  - `AppendFlagEscape(...)` override
  - `ComputeObjectFilenames(...)` override
  - typed `GetGlobalFastbuildGenerator()` accessors
  - `AdditionalCleanFiles(...)`
- Private overrides:
  - `ConvertToIncludeReference(...)`
  - `MaybeRelativeToWorkDir(...)`

## Control Flow

1. Backend creation code instantiates this class for a directory when the global FASTBuild generator is active.
2. The backend calls `Generate()` to produce target/config output for that directory.
3. During generation, overridden path and escaping hooks are used wherever the inherited local-generator logic requests them.

## Dependencies

- Inherits from `cmLocalCommonGenerator`, reusing the shared local-generator facilities declared there.
- Forward-declares `cmGlobalFastbuildGenerator`, `cmGlobalGenerator`, and `cmMakefile`.
- Uses `cmOutputConverter::OutputFormat` in the include-reference override signature.

## Integration Points

- Implemented in `cmLocalFastbuildGenerator.cxx`.
- Acts as the FASTBuild-specific specialization point for the broader local-generator framework.
- Its typed global-generator accessors are the narrow bridge from generic local-generator code to FASTBuild-only global services.

## Risks

- As an override-heavy subclass, any changes to base-class virtual contracts can break this header quickly.
- The private path-conversion overrides encode FASTBuild-specific semantics that are easy to bypass accidentally if future code calls base helpers directly.

## Test and Build Signals

- Compilation confirms that override signatures still match the inherited virtual interface.
- FASTBuild backend tests indirectly validate the presence and behavior of this class’s overrides and helper methods.
