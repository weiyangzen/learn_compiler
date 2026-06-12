# Research: sources/cmake/Source/cmInstallFilesCommand.cxx

## Purpose
Implements the legacy `install_files()` command by converting its historical signatures into modern `cmInstallFilesGenerator` instances.

## Important APIs/Data Structures
- `cmInstallFilesCommand` parses the public command.
- `FindInstallSource` resolves relative inputs against binary and source directories, preferring build-tree files.
- `CreateInstallGenerator` constructs a `cmInstallFilesGenerator` with default component and message settings.
- `FinalAction` supports the legacy extension/regex forms by expanding file names later via `AddGeneratorAction`.

## Control Flow
The command validates arity, enables the install target, and reads the destination. If the second argument is `FILES`, it resolves listed files immediately and creates a generator. Otherwise it defers processing via a generator action, where `FinalAction` either rewrites base names using the provided extension or expands a glob regex, resolves each derived path, and then creates the file-install generator. The default install component is registered with the global generator.

## Dependencies
Depends on `cmExecutionStatus`, `cmMakefile`, `cmGlobalGenerator`, `cmLocalGenerator`, `cmInstallFilesGenerator`, `cmInstallGenerator`, `cmSystemTools`, and `cmGeneratorExpression`.

## Integration Points
Acts as a compatibility bridge from the old command syntax into the general install-generator pipeline used by the rest of the subsystem.

## Risks
This is legacy behavior with delayed evaluation paths, so edge cases around globbing and extension rewriting are easy to preserve incorrectly. It also strips the leading slash from destinations unconditionally to force prefix-relative installs.

## Test/Build Signals
Tests should cover immediate `FILES` mode, extension-based late expansion, regex globbing, binary-vs-source preference, and destination normalization.
