# Research: sources/cmake/Templates/MSBuild/FlagTables/v11_CL.json

## Purpose
This file defines the Visual Studio 2012 (`v11`) MSBuild flag table for the C/C++ compiler tool. It updates the CL mapping model for the `v11` toolset while preserving the shared JSON schema used across MSBuild flag tables.

## Important APIs/data structures
- The JSON array contains 142 entries spanning 72 property names.
- Each entry uses `name`, `switch`, `comment`, `value`, and `flags`.
- Core property families remain similar to `v10`: debug information, managed compilation, warnings, optimization, inlining, exception handling, runtime library, precompiled headers, calling convention, compile-as mode, definitions, include paths, code generation, and diagnostics.
- `v11` adds toolset-era properties such as `CompileAsWinRT`, `WinRTNoStdLib`, and `SDLCheck`, expanding the compiler model for Windows Runtime and stricter security diagnostics.
- `flags` include `UserValue`, `UserFollowing`, `UserRequired`, `SemicolonAppendable`, `Continue`, and `UserIgnored`.

## Control flow
- The file is purely declarative.
- Consumers match CL switches and populate normalized MSBuild properties, including explicit default states represented by empty-switch entries.
- Repeated properties define enum choices or additive inputs, enabling parser-driven reconstruction of richer compiler settings.

## Dependencies
- The file depends on the shared MSBuild flag-table interpreter.
- It assumes the feature set and switch spellings of the VS 2012 compiler toolchain.

## Integration points
- It is used by CMake’s Visual Studio/MSBuild generator path for `v11` C and C++ targets.
- The additional WinRT- and SDL-related properties align this file with the evolving MSBuild project model introduced after `v10`.

## Risks
- Consumers must distinguish `v11` from `v10`; otherwise newer properties such as WinRT toggles could be lost or misread.
- Default-state entries and appendable payload flags remain a source of subtle parser bugs if order or precedence is mishandled.

## Test/build signals
- The file itself is untested directly, but versioned generator tests likely depend on it.
- Failures would show up as broken `.vcxproj` compiler settings, missing WinRT/SDL options, or unstable command-line round-tripping for `v11`.
