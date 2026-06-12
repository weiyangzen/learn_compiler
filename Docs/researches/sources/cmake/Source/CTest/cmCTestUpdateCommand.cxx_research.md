# Research: sources/cmake/Source/CTest/cmCTestUpdateCommand.cxx

## Purpose
Implements the `ctest_update` script/handler command. It detects the active VCS, chooses the matching `cmCTestVC` subclass, performs cleanup/update/version-only behavior, and writes `Update.xml` plus optional return values.

## Important APIs/Data Structures
- Local helpers `DetermineType`, `DetectVCS`, `TypeToString`, `TypeToCommandKey`, and `MakeVC` translate filesystem state or command names into the appropriate VCS handler class.
- `cmCTestUpdateCommand::ExecuteUpdate` owns argument resolution, log/XML file creation, VCS object setup, update execution, and `RETURN_VALUE` definition.
- `InitialPass` binds `SOURCE`, `RETURN_VALUE`, `VERSION_ONLY`, `VERSION_OVERRIDE`, and `QUIET` through the generic argument parser.

## Control Flow
- The command resolves source directory, current tag, update command, version-override settings, and VCS type from explicit arguments first and makefile definitions second.
- It opens `LastUpdate_<tag>.log` and `Update.xml`, forces an English locale for parser stability, creates the correct `cmCTestVC` subclass, and runs cleanup plus update/version-only logic.
- After the update step it emits structured XML with timing, command line, VCS type, optional change id, path counts, and a synthesized return-status message for local modifications or command failure.

## Dependencies
- Depends on `cmCTest`, `cmMakefile`, `cmArgumentParser`, `cmCLocaleEnvironmentScope`, `cmGeneratedFileStream`, `cmXMLWriter`, and all concrete VCS handler subclasses (`CVS`, `SVN`, `BZR`, `GIT`, `HG`, `P4`).

## Integration Points
- This is the bridge from CTest script language into repository-update behavior used by dashboard/nightly workflows.
- Its `Update.xml` output and optional `RETURN_VALUE` definition feed later submission stages and script logic.

## Risks
- Auto-detection depends on both repository markers and command naming; unusual wrappers or custom layouts can force the wrong VCS type unless variables are set explicitly.
- Locale handling matters because downstream parsing expects English tool output.
- The command treats locally modified/conflicting files as an update error signal even if the underlying VCS command itself succeeded.

## Test/Build Signals
- Strong signals include `Update.xml`, `LastUpdate_<tag>.log`, path-count logging for updated/modified/conflicting files, and the optional `RETURN_VALUE` makefile definition.
- Configuration failures surface early through explicit `status.SetError(...)` messages for missing source directories, tags, commands, or output files.
