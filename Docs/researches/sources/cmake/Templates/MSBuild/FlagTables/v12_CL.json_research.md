# Research: sources/cmake/Templates/MSBuild/FlagTables/v12_CL.json

## Purpose
This file defines the Visual Studio 2013 (`v12`) MSBuild flag table for the C/C++ compiler. It evolves the CL mapping to the `v12` toolset while keeping the same declarative translation format.

## Important APIs/data structures
- The JSON array contains 144 entries and 72 distinct properties.
- Each entry uses `name`, `switch`, `comment`, `value`, and `flags`.
- Major property groups mirror earlier CL tables: debug info, managed compilation, warnings, optimization, inlining, exception handling, runtime libraries, security/codegen toggles, precompiled headers, calling conventions, compile modes, diagnostics, definitions, includes, and outputs.
- Compared with `v11`, the summary shows explicit `BufferSecurityCheck` coverage in the property set and slightly expanded entry count, indicating refined compiler modeling for the newer toolset.
- `flags` include `UserValue`, `UserFollowing`, `UserRequired`, `SemicolonAppendable`, `Continue`, and `UserIgnored`.

## Control flow
- The file is static lookup data.
- Consumers map CL switches to property/value assignments, including explicit default states represented by empty switches.
- Multi-value and payload-bearing options depend on the `flags` metadata to decide whether to append, consume a following token, or require a user value.

## Dependencies
- It depends on the common MSBuild flag-table loader.
- Semantics match the VS 2013 compiler and its project model expectations.

## Integration points
- It is used by CMake when generating or interpreting `v12` Visual Studio C/C++ project settings.
- It extends the versioned compiler translation chain from `v10` and `v11`, allowing toolset-specific project fidelity.

## Risks
- The table must stay in sync with `v12` compiler behavior; otherwise project regeneration can lose or mutate compiler settings.
- Because the file is both large and version-specific, maintenance drift between neighboring toolset files is a real risk.

## Test/build signals
- There are no direct tests inside the file.
- External signals include correct `.vcxproj` compiler property emission and faithful reconstruction of `v12` compiler command lines.
