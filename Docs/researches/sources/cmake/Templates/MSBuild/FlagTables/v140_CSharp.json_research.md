# Research: sources/cmake/Templates/MSBuild/FlagTables/v140_CSharp.json

## Purpose
This file is the Visual Studio 2015 (`v140`) C# compiler flag table. It maps generated project properties onto command-line fragments for the C# compiler path, allowing MSBuild-oriented project generation to serialize C# settings in a tool-version-specific way.

## Important APIs/Data Structures
The file is a JSON array with 73 rows across 38 distinct property names. Each row uses the shared flag-table schema of `name`, `switch`, `comment`, `value`, and `flags`.

Key option families include:
- Output/configuration: `ProjectName`, `OutputType`, `DocumentationFile`, `PdbFile`, `FileAlignment`.
- Platform/runtime: `Platform`, `SubsystemVersion`, `NoStdLib`.
- Diagnostics: `WarningLevel`, `WarningsAsErrors`, `TreatWarningsAsErrors`, `ErrorReport`.
- Debug/optimization: `DebugSymbols`, `DebugType`, `Optimize`, `CheckForOverflowUnderflow`.
- Assembly/signing/resources: `AssemblyOriginatorKeyFile`, `KeyContainerName`, `DelaySign`, `ApplicationIcon`, `ApplicationManifest`, `Win32Resource`.
- References/modules: `References`, `AddModules`, `AdditionalLibPaths`.

The C# table uses `CommaAppendable` for at least one user-driven list, `SemicolonAppendable` for multi-path/module collections, and `UserRequired` for options that need an accompanying payload such as `ProjectName` or `LangVersion`. `WarningsAsErrors` in this version is represented only by bare toggles (`warnaserror`, `warnaserror-`, `warnaserror+`) rather than a value-carrying selective form.

## Control Flow
The file is declarative. The implied consumer flow is:
1. Parse the JSON array.
2. Match rows by C# property name.
3. Choose enum rows for properties like `OutputType`, `Platform`, `DebugType`, or `WarningLevel`.
4. For value-bearing rows marked `UserValue`/`UserRequired`, append the supplied payload to the switch.
5. Serialize list-like fields using the append behavior encoded in the flags.

Because many switches use suffix forms like `out:` or `platform:x64`, the consumer must preserve exact switch text and not normalize delimiters naively.

## Dependencies
The file is self-contained valid JSON. At runtime it depends on:
- A generic flag-table interpreter shared with other MSBuild templates.
- A toolset selector that chooses the `v140` C# table.
- A producer of C# project properties whose values match the table's enum and user-value expectations.

## Integration Points
The path indicates integration with Visual Studio/MSBuild project generation rather than direct source compilation logic. The property names correspond to user-visible compiler settings that can be projected into a generated `.csproj` or command invocation.

Important integration surfaces include:
- `References` and `AddModules`, which connect resolved assembly/module dependencies into the compile step.
- `LangVersion`, which lets project metadata select language-version behavior through a user-supplied payload.
- `DebugType`, `DebugSymbols`, and `PdbFile`, which tie debugging artifact generation to the compiler invocation.

## Risks
- Empty `comment` fields mean the consumer cannot rely on this table for rich UI text; it is primarily a serialization contract.
- Selective warnings-as-errors payloads are not modeled in this version, so newer consumer expectations could overfit later schemas.
- Correct quoting and delimiter handling for file paths, references, and module lists is deferred entirely to the table consumer.
- As with the other versioned tables, misuse across toolset versions can introduce unsupported switch combinations.

## Test/Build Signals
The file parses as valid JSON and contains 73 rows. Concrete build/test signals in the data include:
- Artifact-oriented options such as `ProjectName`, `DocumentationFile`, `PdbFile`, and `Win32Resource`.
- Debug/optimization coverage via `DebugType`, `DebugSymbols`, and `Optimize`.
- Strictness controls via `WarningLevel`, `WarningsAsErrors`, and `TreatWarningsAsErrors`.

No executable tests live in the file. Validation in this subset is limited to schema correctness, JSON parsing, and coherence of the option set as a C# compiler flag table.
