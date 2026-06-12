# Research: sources/cmake/Templates/MSBuild/FlagTables/v12_CSharp.json

## Purpose
This file defines the Visual Studio 2013 (`v12`) MSBuild flag table for the C# compiler. It continues the stable C# option translation model under a version-specific toolset file.

## Important APIs/data structures
- The top-level array has 73 entries and 38 distinct property names.
- Each entry follows the common schema `name`, `switch`, `comment`, `value`, and `flags`.
- Important property groups include outputs, documentation, platform, references/modules, resource/icon/manifest inputs, debug/optimization settings, warning policy, unsafe/overflow behavior, constants, language version, signing material, search paths, and extra compiler options.
- `flags` include `UserValue`, `UserRequired`, `SemicolonAppendable`, `CommaAppendable`, and `Continue`.

## Control flow
- The file contains no executable logic.
- External code translates `csc` switches into MSBuild properties and collections based on switch matches and `flags` semantics.
- The overall shape matches `v10` and `v11`, so version selection rather than schema differences governs control flow.

## Dependencies
- It depends on the shared flag-table consumer used by the MSBuild generator path.
- Semantics are tied to the VS 2013 C# compiler/project model.

## Integration points
- It supports CMake’s `v12` MSBuild generation for C# projects and mixed-language solutions.
- Stable property naming helps CMake preserve higher-level project information even when compiler switches are represented differently on the command line.

## Risks
- High similarity with earlier versions creates duplication risk and makes subtle toolset-specific differences easy to overlook.
- Reference, constant, and warning list handling remains sensitive to append semantics in the consumer.

## Test/build signals
- There are no tests in the file itself.
- Effective signals are correct `.csproj` output and accurate `v12` compiler flag round-tripping.
