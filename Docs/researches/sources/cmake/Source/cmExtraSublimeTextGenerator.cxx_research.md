# Research: sources/cmake/Source/cmExtraSublimeTextGenerator.cxx

## Purpose
Implements the deprecated Sublime Text 2 extra generator that writes `.sublime-project` files with folder, build-system, and optional environment settings.

## Important APIs/Data Structures
- `Generate`, `CreateProjectFile`, and `CreateNewProjectFile` orchestrate project-file emission.
- `AppendAllTargets` and `AppendTarget` build the `build_systems` array.
- `BuildMakeCommand` adapts command arrays for different primary generators.
- `ComputeFlagsForObject`, `ComputeDefines`, and `ComputeIncludes` derive per-source compile metadata.
- `MapSourceFileFlags` stores extracted flags per source file.
- `Open` optionally launches Sublime using `CMAKE_SUBLIMETEXT_EXECUTABLE`.

## Control Flow
Generation starts by reading global settings that exclude the build tree and inject environment variables. For each CMake project, `CreateNewProjectFile` writes the folder list, build-system entries, and optional `env` section keyed by `CMAKE_SYSTEM_NAME`. `AppendAllTargets` adds aggregate, clean, global, utility, and library/executable targets. While appending target entries, the generator also computes per-source compile flags, definitions, and includes, then extracts a filtered subset of compiler options via regex into `sourceFileFlags`, although that collected map is not emitted in this file. The `Open` path verifies or launches the generated project through the configured Sublime executable.

## Dependencies
- `cmGeneratedFileStream`, `cmGlobalGenerator`, `cmLocalGenerator`, `cmGeneratorTarget`, `cmSourceFile`.
- `cmGeneratorExpressionInterpreter`-based evaluation through local-generator helper APIs.
- `cmsys::RegularExpression` for compiler-flag extraction.
- `cmSystemTools`, `cmList`, and `cmake`.

## Integration Points
This generator is another extra-generator consumer of the normal project map and target graph. It also uses cache/global settings to control build-tree exclusion, environment injection, and IDE launching.

## Risks
- `sourceFileFlags` is populated but not serialized here, suggesting dead code, lost functionality, or reliance on external consumers not visible in this subset.
- Environment-setting parsing requires `NAME=VALUE` tokens and hard-fails on malformed entries.
- JSON is hand-written, so escaping issues remain possible.
- The implementation is tied to an obsolete Sublime Text 2 project format.

## Test/Build Signals
Useful checks include generation for Ninja/Makefiles/NMake/MinGW, environment-setting parsing, build-tree exclusion behavior, `Open` dry-run/launch behavior, and correctness of generated command arrays.
