# Research: sources/cmake/Templates/MSBuild/FlagTables/v141_Link.json

## Purpose
This file is the Visual Studio 2017 (`v141`) linker flag table. It serializes linker-related MSBuild properties into `link.exe` switch fragments for the `v141` toolset.

## Important APIs/Data Structures
The file is a JSON array with 172 rows across 81 distinct property names, using the same schema as the other Link flag tables. Most option families match `v140_Link.json`, including output paths, manifests, CLR/link-time-code-generation behavior, security toggles, target machine selection, and subsystem configuration.

The concrete version delta visible in this subset is `TargetMachine`: `v141` adds an additional `MACHINE:ARM64` mapping (`MachineARM64`), increasing that family from 12 to 13 variants. This indicates the linker table is version-gated for platform availability, not just for switch spelling.

Flags used in the file include `UserValue`, `UserRequired`, `SemicolonAppendable`, `CaseInsensitive`, `SpaceAppendable`, `Continue`, and `UserIgnored`, which together define how the table consumer must build final arguments.

## Control Flow
The implied control flow matches the earlier linker table:
1. Parse the JSON array.
2. Resolve linker property names to candidate rows.
3. Select the appropriate row for enum/boolean values.
4. Append payloads for paths, section specifications, symbol lists, and numeric values according to the `flags`.
5. Respect special serialization semantics like case-insensitive matching and continued/user-following values.

The enlarged `TargetMachine` family makes version-aware lookup important: the producer may now emit ARM64 as a legitimate target for `v141`.

## Dependencies
The file is valid standalone JSON. Runtime dependencies are the shared flag-table interpreter, toolset-selection logic for `v141`, and upstream project-generation code that emits symbolic linker-property values compatible with the table.

## Integration Points
The table integrates with the linker stage of generated Visual Studio/MSBuild builds. Strong integration cues include:
- Platform targeting via `TargetMachine`.
- Final binary behavior via `SubSystem`, `LinkDLL`, `LargeAddressAware`, and security flags.
- Deployment/signing/WinMD workflows via manifest and Windows metadata entries.

## Risks
- Platform-target expansion means a stale or version-agnostic consumer could reject or silently drop valid ARM64 target settings.
- The file still exposes many user-supplied path and list properties, so quoting/order bugs remain a significant integration risk.
- Because the schema is unchanged while capabilities evolve, incompatibilities can be subtle and appear only for specific property values.

## Test/Build Signals
The file parses as valid JSON and contains 172 rows. The main build signals are:
- Incremental version growth from `v140` while preserving schema stability.
- Explicit `TargetMachine` expansion for ARM64, showing the table is coupled to platform-support evolution.
- Continued coverage of linker diagnostics, artifacts, manifests, and security properties.

No executable tests are embedded. Validation in this subset is successful JSON parsing and coherence of the version-to-version option set.
