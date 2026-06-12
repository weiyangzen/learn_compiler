# Research: sources/cmake/Templates/MSBuild/FlagTables/v141_CSharp.json

## Purpose
This file is the Visual Studio 2017 (`v141`) C# compiler flag table. It plays the same serialization role as `v140_CSharp.json`, mapping project properties into version-specific C# compiler switch fragments.

## Important APIs/Data Structures
The file is a JSON array with 73 rows over 38 distinct property names, matching the entry count and option-family count seen in the `v140` C# table. The schema is unchanged:
- `name`: project/compiler property identifier.
- `switch`: compiler switch fragment.
- `comment`: label text, mostly empty in this file.
- `value`: enum or placeholder value.
- `flags`: payload/append behavior.

The option surface covers output type, platform, debugging, optimization, warning strictness, references/modules, resources, signing, manifests, and language version selection. Notable rows include `LangVersion`, `DebugType`, `WarningsAsErrors`, `References`, and `ProjectName`.

The `DebugType` family still contains `none`, `full`, `pdbonly`, and `embedded`. `WarningsAsErrors` remains toggle-only in this version and does not yet expose the later payload-carrying `warnaserror:` form.

## Control Flow
The consumer flow is unchanged from `v140`:
1. Parse the JSON table.
2. Match entries by `name`.
3. Use `value` to select enum rows.
4. Append required user payloads for rows marked `UserValue` and `UserRequired`.
5. Apply delimiter behavior for list-like rows using `SemicolonAppendable` or `CommaAppendable`.

Because the table shape matches `v140`, a version-aware consumer can likely reuse most of the same dispatch code here.

## Dependencies
The file is standalone valid JSON. Its effective dependencies are the common flag-table parser, a Visual Studio toolset selector for `v141`, and upstream C# property producers that feed matching values and payloads.

## Integration Points
This table integrates with generated MSBuild/C# project configuration. The main integration points are:
- Reference/module wiring through `References` and `AddModules`.
- Debug artifact selection through `DebugSymbols`, `DebugType`, and `PdbFile`.
- Build strictness and language selection through `WarningLevel`, `WarningsAsErrors`, `TreatWarningsAsErrors`, and `LangVersion`.

## Risks
- The table is almost schema-identical to `v140`, which is convenient, but it also means a consumer might accidentally assume no versioning is necessary and miss later changes in newer toolsets.
- Empty comments reduce its usefulness as a standalone documentation source; it is primarily machine-readable serialization data.
- User-supplied reference and path values still require robust quoting and delimiter handling outside the file.

## Test/Build Signals
The file parses as valid JSON and contains 73 rows. Signals visible in the data include:
- Coverage of output, debug, and warning behaviors expected from a production C# compile step.
- Persistence of `LangVersion`, indicating language-version control is still driven through this table.
- Presence of both `WarningsAsErrors` and `TreatWarningsAsErrors`, which suggests separate handling for global and mode-like warning strictness behavior.

No executable tests are present. Validation for this subset is correct JSON parsing and consistent schema shape with the surrounding flag-table family.
