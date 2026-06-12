# Research: sources/cmake/Source/cmInstallProgramsCommand.cxx

## Purpose
Implements the legacy `install_programs()` command by translating its old signatures into `cmInstallFilesGenerator` instances in program mode.

## Important APIs/Data Structures
- `cmInstallProgramsCommand` validates arguments, enables install support, and schedules deferred processing via `AddGeneratorAction`.
- `FinalAction` handles either explicit file lists or a single glob pattern.
- `FindInstallSource` resolves relative program paths with build-tree preference.

## Control Flow
The command always defers actual file resolution to a generator action. `FinalAction` determines whether the syntax is `FILES ...` or glob-based, collects absolute program paths, normalizes the destination under the install prefix by stripping its leading slash, and creates a `cmInstallFilesGenerator` with `Programs=true`. The default component is registered immediately with the global generator.

## Dependencies
Depends on `cmExecutionStatus`, `cmMakefile`, `cmGlobalGenerator`, `cmLocalGenerator`, `cmInstallFilesGenerator`, `cmInstallGenerator`, `cmSystemTools`, and `cmGeneratorExpression`.

## Integration Points
Compatibility wrapper that reuses the modern file-install generator for historical `install_programs` semantics.

## Risks
Like `install_files()`, this is legacy behavior with deferred expansion and glob support. Destination rewriting assumes the command always installs beneath the prefix, which is part of its historical contract.

## Test/Build Signals
Good tests include `FILES` mode, glob mode, binary-vs-source resolution, and confirmation that generated rules use program install type rather than plain files.
