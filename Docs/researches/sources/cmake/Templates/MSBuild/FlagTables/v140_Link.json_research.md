# Research: sources/cmake/Templates/MSBuild/FlagTables/v140_Link.json

## Purpose
This file is the Visual Studio 2015 (`v140`) linker flag table. It converts generated MSBuild linker properties into concrete `link.exe` switch fragments, covering executable, DLL, CLR, manifest, security, and platform-targeting behavior.

## Important APIs/Data Structures
The file is a JSON array with 171 rows spanning 81 distinct property names. Each row uses the common flag-table object shape:
- `name`: logical linker property such as `SubSystem`, `TargetMachine`, or `GenerateDebugInformation`.
- `switch`: linker switch fragment such as `DEBUG`, `SUBSYSTEM:WINDOWS`, `MACHINE:X64`, or an empty string for a not-set/default state.
- `comment`: human-readable label.
- `value`: enum token, boolean-like string, or empty string for user payload slots.
- `flags`: serialization hints including `UserValue`, `UserRequired`, `SemicolonAppendable`, `CaseInsensitive`, `SpaceAppendable`, `Continue`, and `UserIgnored`.

Major option families include:
- Output/artifacts: `OutputFile`, `ImportLibrary`, `ProgramDatabaseFile`, `MapFileName`, `ManifestFile`, `WindowsMetadataFile`.
- Platform/runtime: `SubSystem`, `TargetMachine`, `LargeAddressAware`, `LinkDLL`, `Driver`.
- Security/hardening: `DataExecutionPrevention`, `RandomizedBaseAddress`, `ImageHasSafeExceptionHandlers`, `AppContainer`, `SetChecksum`.
- CLR/managed linking: `CLRImageType`, `CLRSupportLastError`, `CLRThreadAttribute`, `CLRUnmanagedCodeCheck`, `TurnOffAssemblyGeneration`.
- Diagnostics/progress: `ShowProgress`, `LinkStatus`, `LinkErrorReporting`, `TreatLinkerWarningAsErrors`.

`TargetMachine` already spans 12 encoded variants in this version. `CaseInsensitive` on some rows implies the consumer may need tolerant value matching for selected switches.

## Control Flow
The file is data-driven and expects a consumer to:
1. Parse the table.
2. Group or search rows by linker property name.
3. Select rows by enum/boolean value.
4. Append user payloads for path, numeric, or list options marked `UserValue`.
5. Preserve argument-shape semantics for `SpaceAppendable`, `Continue`, and case-insensitive matches.

The presence of empty-switch rows such as the `ShowProgress` "Not Set" state means the consumer must preserve an explicit unset state without emitting an argument.

## Dependencies
The JSON has no in-file dependencies, but it relies on:
- A shared loader for MSBuild flag tables.
- A generator path that chooses the `v140` Link table for the appropriate Visual Studio toolset.
- Upstream linker-property producers that use the expected symbolic values such as `MachineX64`, `Windows`, or `LinkTimeCodeGenerationUseFastLinkTimeCodeGeneration`.

## Integration Points
The table sits at the boundary between generated project metadata and final linker command synthesis. Integration signals visible in the table include:
- `ManifestEmbed`, `ManifestInput`, and `EnableUAC`, tying linker behavior to deployment/manifest generation.
- `GenerateWindowsMetadata` and related signing fields, connecting WinMD production into the build graph.
- `ProfileGuidedDatabase`, `LinkTimeCodeGeneration`, and `FunctionOrder`, indicating interaction with optimization/profile-guided build stages.

## Risks
- The table is broad and version-specific, so unsupported reuse across toolsets can miss newer target machines or security options.
- User-provided file/path fields are numerous; quoting and ordering mistakes in the consumer are a major failure mode.
- Complex managed-linking families (`CLR*`, WinMD signing) require producer and consumer to agree on exact value enums.
- `CaseInsensitive` and `UserIgnored` flags introduce behavior beyond simple switch emission; a simplistic parser would lose semantics.

## Test/Build Signals
The file parses as valid JSON and contains 171 rows. Strong build-signal evidence includes:
- Full artifact-path coverage (`OutputFile`, `ImportLibrary`, `ProgramDatabaseFile`, `ManifestFile`).
- Multiple diagnostics and progress controls (`ShowProgress`, `LinkStatus`, `LinkErrorReporting`).
- Security-sensitive toggles (`DataExecutionPrevention`, `RandomizedBaseAddress`, `ImageHasSafeExceptionHandlers`) that indicate the table affects final binary properties.

No executable tests are included. Available validation signals are JSON correctness and the internal completeness expected of a linker serialization table.
