# Research: sources/cmake/Source/cmInstallDirectoryGenerator.cxx

## Purpose
Implements install-script generation for `install(DIRECTORY ...)`.

## Important APIs/Data Structures
- Stores raw directory list, file permissions, directory permissions, literal extra arguments, and an optional flag.
- `ActionsPerConfig` is enabled if destination or any source directory contains generator expressions.
- `GetDirectories` evaluates generator expressions and collapses an all-empty input list to a single empty sentinel.
- `AddDirectoryInstallRule` emits the final `file(INSTALL TYPE DIRECTORY ...)` call through the base class.

## Control Flow
The constructor decides whether configuration-specific actions are needed. `Compute` binds the local generator. Script generation either emits one direct install rule or delegates to per-config generation. Per-config logic evaluates directories, converts non-empty relative entries to absolute source-directory paths, and hands the resolved list to `AddInstallRule`.

## Dependencies
Depends on `cmInstallGenerator`, `cmGeneratorExpression`, `cmList`, `cmLocalGenerator`, `cmMakefile`, `cmSystemTools`, and `cmInstallType`.

## Integration Points
Created by `cmInstallCommand.cxx` for directory installs. It relies on the base install generator for component filtering and actual script syntax emission.

## Risks
Empty-directory sentinel behavior is subtle but intentional; callers expecting actual paths may be surprised. Generator-expression evaluation can also produce per-config path sets that differ significantly from the source declaration.

## Test/Build Signals
Good signals include empty-directory installs, generator-expression destinations, relative-path normalization, and literal extra arguments such as permission or source-permission modifiers.
