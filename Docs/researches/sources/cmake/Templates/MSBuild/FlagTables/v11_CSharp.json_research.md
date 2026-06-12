# Research: sources/cmake/Templates/MSBuild/FlagTables/v11_CSharp.json

## Purpose
This file defines the Visual Studio 2012 (`v11`) MSBuild flag table for the C# compiler toolchain. It retains the same broad compiler option mapping as the `v10` table while being version-scoped for the `v11` generator path.

## Important APIs/data structures
- The top-level array has 73 entries and 38 properties.
- Each entry contains `name`, `switch`, `comment`, `value`, and `flags`.
- Major property groups include output type, docs, platform, references/modules, resource/icon/manifest inputs, debug configuration, optimization, warning controls, unsafe/overflow behavior, constants, language version, signing inputs, subsystem entry point, search paths, and additional options.
- `flags` include `UserValue`, `UserRequired`, `SemicolonAppendable`, `CommaAppendable`, and `Continue`.

## Control flow
- There is no embedded logic.
- The table drives external command-line parsing and project-property emission by matching `csc` switches to normalized MSBuild settings.
- Repeated properties represent enum alternatives or additive collections, especially for references and warning lists.

## Dependencies
- It depends on the same JSON schema consumer as other MSBuild tool tables.
- Semantics are tied to the VS 2012 C# compiler and its associated project model.

## Integration points
- It integrates with CMake’s generation of MSBuild-based C# projects under the `v11` toolset.
- Similarity to the `v10` file suggests version partitioning is used even when the switch surface is stable, simplifying generator selection logic.

## Risks
- Version partitioning can lead to maintenance duplication; a fix may need to be propagated to multiple nearly identical files.
- Parser bugs in appendable or required-value fields would most visibly affect references, constants, and warning configuration.

## Test/build signals
- No tests are embedded here.
- Practical signals are correct `.csproj` property emission and faithful round-trip handling of C# compiler flags for `v11`.
