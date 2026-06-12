# Research: sources/cmake/Source/cmInstallFilesGenerator.cxx

## Purpose
Implements install-script generation for plain file and program installation rules.

## Important APIs/Data Structures
- Constructor stores file list, destination, permission string, rename value, `Programs` mode, and `Optional`, and decides whether per-config actions are required.
- `GetDestination`, `GetRename`, and `GetFiles` evaluate generator expressions.
- `AddFilesInstallRule` selects `cmInstallType_PROGRAMS` vs. `cmInstallType_FILES` and delegates emission to the base class.

## Control Flow
During construction the generator scans destination, rename, and file entries for generator expressions and enables per-config emission if any are found. `Compute` records the local generator. Script generation either emits a single rule directly or resolves config-specific destination/rename/file lists and emits a `file(INSTALL)` rule for that configuration.

## Dependencies
Depends on `cmInstallGenerator`, `cmGeneratorExpression`, `cmInstallType`, and `cmList`.

## Integration Points
Used both by modern `install(FILES|PROGRAMS ...)` handling and by legacy compatibility commands such as `install_files()` and `install_programs()`.

## Risks
Rename is evaluated per config, which is flexible but can yield divergent installed filenames across configurations. The generator assumes file paths are already validated upstream.

## Test/Build Signals
Behavioral tests should cover program-vs-file type selection, per-config rename/destination evaluation, generator-expression file lists, and optional installs.
