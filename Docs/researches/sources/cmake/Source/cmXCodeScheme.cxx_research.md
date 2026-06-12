# Research: sources/cmake/Source/cmXCodeScheme.cxx

## Purpose
Implements generation of shared Xcode scheme (`.xcscheme`) files for native targets, including build, test, launch, profile, analyze, and archive actions.

## Important APIs/Data Structures
- `WriteXCodeSharedScheme` creates the target scheme file on disk.
- `WriteXCodeXCScheme` emits the root XML structure.
- Action writers such as `WriteBuildAction`, `WriteTestAction`, `WriteLaunchAction`, `WriteProfileAction`, `WriteAnalyzeAction`, and `WriteArchiveAction` emit specific scheme sections.
- Helper methods resolve configuration names, executable/testability, buildable references, working directories, LLDB init files, and optional launch diagnostics.

## Control Flow
The generator creates the `xcshareddata/xcschemes` directory, opens a `cmGeneratedFileStream`, and writes XML through `cmXMLWriter`. It derives default launch and test configurations from target properties, falls back to `Debug`/`Release`, and then writes all action sections in a fixed order.

Launch-action generation is the most complex path: it emits debugger settings, optional GPU/sanitizer diagnostics, optional runnable overrides, command-line arguments, environment variables, and additional diagnostic options based on target properties. Configuration lookups degrade to the first available configuration when a requested one is missing.

## Dependencies
- `cmGeneratedFileStream`, `cmXMLWriter`, and `cmSystemTools` for file creation and XML emission.
- `cmGeneratorTarget`, `cmLocalGenerator`, `cmGlobalGenerator`, and `cmGeneratorExpression` for target properties and generator-time evaluation.
- `cmList`, `cmStringAlgorithms`, `cmValue`, and `cmStateTypes`.

## Integration Points
This file integrates deeply with CMake’s Xcode generator: it consumes `cmXCodeObject` targets, project container paths, per-target scheme properties, and generator expressions to create IDE-facing scheme metadata.

## Risks
Many behaviors are property-driven, so invalid property values can generate odd but syntactically valid schemes. The code hardcodes Xcode XML attributes and versioning assumptions such as `"version" = "1.3"` and `LastUpgradeVersion` formatting. Some features are mutually exclusive by convention, such as address sanitizer versus thread sanitizer, and the implementation enforces only parts of that relationship.

## Test/Build Signals
Tests should compare generated schemes for executable versus non-executable targets, custom launch/test configurations, generator-expression-based working directories, sanitizer/diagnostic toggles, environment and argument injection, and empty test lists. Build coverage comes from Xcode generator targets and XML writer support.
