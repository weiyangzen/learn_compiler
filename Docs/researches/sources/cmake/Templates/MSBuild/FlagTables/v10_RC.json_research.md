# Research: sources/cmake/Templates/MSBuild/FlagTables/v10_RC.json

## Purpose
This file defines the Visual Studio 2010 (`v10`) MSBuild flag table for the Windows resource compiler (`RC`). It is a small mapping from resource-compiler switches to MSBuild properties.

## Important APIs/data structures
- The file is a JSON array with 8 entries and 8 distinct properties.
- Entry schema matches the rest of the flag tables: `name`, `switch`, `comment`, `value`, `flags`.
- Properties cover standard include path suppression, progress display, startup banner suppression, null-terminated strings, preprocessor definitions, undefinitions, additional include directories, and resource output file naming.
- `flags` are `UserValue` and `SemicolonAppendable` for the list/payload-bearing entries.

## Control flow
- There is no internal logic.
- Consumer code maps direct switches like `X`, `v`, `nologo`, `D`, `u`, `I`, and `fo` into resource compiler property settings.

## Dependencies
- The file depends on the common JSON flag-table machinery.
- Switch semantics assume the `rc.exe` command-line model used in VS 2010.

## Integration points
- It supports `.rc` handling within generated Visual Studio projects by bridging raw flags to MSBuild resource tool properties.
- The overlap with compiler-style defines and include directories helps resource compilation share project-wide configuration data.

## Risks
- The table is intentionally minimal; unsupported RC switches would require external handling.
- Since several entries are additive lists, parser bugs could scramble resource defines or include paths.

## Test/build signals
- There are no direct tests in the file.
- Regressions would appear as missing resource definitions, wrong output resource names, or incorrect RC command lines in Visual Studio builds.
