# Research: sources/cmake/Source/cmExtraSublimeTextGenerator.h

## Purpose
Declares the deprecated Sublime Text extra generator and the helper surface used to assemble project files and launch the editor.

## Important APIs/Data Structures
- Inherits from `cmExternalMakefileProjectGenerator`.
- `MapSourceFileFlags` maps source paths to extracted compiler-flag lists.
- Helpers cover project-file creation, target enumeration, command construction, compile metadata derivation, and IDE opening.
- Member state tracks `ExcludeBuildFolder` and raw `EnvSettings`.

## Control Flow
The class exposes a generation path centered on `Generate`, with optional post-generation launching through `Open`. Compile metadata helpers are called while target build systems are assembled.

## Dependencies
- Shared extra-generator base class.
- Forward declarations for generated-file stream, target, local-generator, makefile, and source-file types.

## Integration Points
This class integrates with primary-generator names, cache/global settings, source-file property evaluation, and the optional external Sublime executable path.

## Risks
- Compile metadata accumulation is stateful at the call level and easy to make inconsistent if helper call order changes.
- Launching behavior depends on a cache variable outside the class itself.

## Test/Build Signals
Build signals are standard override/forward-declaration correctness. Runtime tests should cover target enumeration, command generation, compile metadata computation, and `Open` behavior.
