# Research: sources/cmake/Source/cmFindProgramCommand.cxx

## Purpose
Implements `find_program()`, including path search, executable validation, Windows executable-extension handling, policy CMP0109 semantics, registry-view defaults, and macOS `.app` bundle resolution.

## Important APIs/Data Structures
- `cmFindProgramCommand::InitialPass`, `FindProgram`, `FindNormalProgram`, `FindNormalProgramNamesPerDir`, `FindNormalProgramDirsPerName`, `FindAppBundle`, and `GetBundleExecutable` define the main workflow.
- The local `cmFindProgramHelper` tracks candidate names, executable extensions, policy state, `BestPath`, and debug reporting.
- `FileIsExecutableCMP0109` encodes OLD/NEW policy behavior for readable-versus-executable files.

## Control Flow
- Constructor configures `find_program` defaults, enables `NamesPerDirAllowed`, sets cache type to `FILEPATH`, and picks a Windows registry view based on CMP0134 and `CMAKE_SIZEOF_VOID_P`.
- `InitialPass` runs common parsing/debug setup, short-circuits cached hits, then asks `FindProgram` for a new result.
- `FindProgram` interleaves app bundle search with normal search according to `SearchAppBundleFirst/Only/Last`.
- Normal search uses `cmFindProgramHelper` either by checking all names per directory or all directories per name; compound names containing `/` are tried directly relative to the current directory.
- `CheckDirectoryForName` appends platform extensions, collapses full paths, validates executability, reports failures, and stores the first acceptable normalized path.
- On Apple, `FindAppBundle` finds a `.app` directory and `GetBundleExecutable` uses CoreFoundation bundle APIs to derive the actual executable path under `Contents/MacOS`.

## Dependencies
- Inherits from `cmFindBase`.
- Uses `cmMakefile`, `cmPolicies`, `cmWindowsRegistry`, `cmSystemTools`, and `cmFindCommon` debug hooks.
- Pulls CoreFoundation on `__APPLE__` and path/executable helpers on all platforms.

## Integration Points
- Defines the behavior behind the procedural `cmFindProgram(...)` command.
- Reads policy CMP0109 and CMP0134 from the active makefile and emits compatibility warnings when OLD/NEW semantics disagree.
- Participates in the generic `find_*` cache and debug-find ecosystem.

## Risks
- Executable detection is platform- and policy-sensitive; changing CMP0109 logic can break legacy projects that relied on readable-but-not-executable files.
- Extension ordering and direct compound-name handling can change which tool wins when multiple names are present.
- The Apple bundle path derivation depends on CoreFoundation APIs and assumes UTF-8 conversion succeeds.

## Test/Build Signals
- High-value tests cover CMP0109 warnings, Windows extension probing, registry-view defaults, `NamesPerDir` versus `DirsPerName`, and `.app` bundle discovery.
- Compile-time signals include `_WIN32`, `__CYGWIN__`, `__MINGW32__`, and `__APPLE__`.
