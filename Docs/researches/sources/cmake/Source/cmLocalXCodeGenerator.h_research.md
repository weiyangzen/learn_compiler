# Research: sources/cmake/Source/cmLocalXCodeGenerator.h

## Purpose
This header declares the local Xcode generator specialization. It exposes the small set of Xcode-specific overrides needed on top of the generic local-generator interface.

## Important APIs/Data Structures
- `GetTargetDirectory(...)`, `AppendFlagEscape(...)`, `Generate()`, `AddGeneratorSpecificInstallSetup(...)`, `ComputeObjectFilenames(...)`, and `AddXCConfigSources(...)` are the full override set.
- The class contains no extra data members, indicating it is mostly a behavioral adapter over base local-generator services.

## Control Flow
- The API suggests a lightweight generator where most work remains in shared or global Xcode code, with this class handling only path/flag/install/source adjustments.
- The presence of both `Generate()` and `AddGeneratorSpecificInstallSetup(...)` shows Xcode requires both generation-time and install-script-time customization.

## Dependencies
- Inherits from `cmLocalGenerator`.
- Depends on `cmGeneratorTarget`, `cmSourceFile`, `cmObjectLocations`, and Xcode-specific global-generator behavior for flag escaping.

## Integration Points
- Hooks directly into target directory naming and object-file mapping used by Xcode project generation.
- Adds generator-specific install script content and XCConfig source registration for Xcode consumers.

## Risks
- Minimal state means behavior is almost entirely in overrides; subtle regressions are likely to come from semantic mismatches with the base class or global Xcode generator.
- Lack of local state also means correctness depends heavily on callers invoking the right overrides in the right phase.

## Test/Build Signals
- Because the API surface is small, tests should focus on install-script output, XCConfig source inclusion, and target/object path layout.
- Snapshot tests of generated Xcode metadata are likely the most efficient validation path for this class.
