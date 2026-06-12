# Research: sources/cmake/Source/cmTargetSourcesCommand.cxx

## Purpose
Implements `target_sources(...)`, covering both ordinary scoped source entries and the richer `FILE_SET` sub-language.

## Important APIs/Data Structures
Uses `cmArgumentParser` structures `FileSetArgs` and `FileSetsArgs` to parse `FILE_SET`, `TYPE`, `BASE_DIRS`, and `FILES`. `TargetSourcesImpl` extends `cmTargetPropCommandBase` and adds `ConvertToAbsoluteContent`, `HandleFileSetMode`, and `HandleOneFileSet`. It integrates with `cmFileSet` and `cm::FileSetMetadata`.

## Control Flow
Ordinary source content flows through the shared base: direct entries append to `SOURCES`, interface entries to `INTERFACE_SOURCES`, after optional path normalization governed by `CMP0076`. If a scope block begins with `FILE_SET`, the command enters dedicated file-set parsing. That path validates reserved names and known types, determines whether the set is default or named, computes visibility from the scope, forbids unsupported combinations such as custom-target file sets, framework-incompatible types, and several interface-library/module-source cases, then creates or reuses a `cmFileSet`. It records files and base directories as backtrace-tagged entries and, for header file sets, automatically appends `$<BUILD_INTERFACE:dir>` include directories to direct/interface include properties.

## Dependencies
Depends on `cmArgumentParser`, `cmFileSet`, `cmFileSetMetadata`, `cmPolicies`, `cmSystemTools`, `cmGeneratorExpression`, `cmTarget`, and the shared parser base.

## Integration Points
This command is the front door for target file-set population, which later feeds installation/export, IDE integration, and language-module handling. It also mutates regular `SOURCES` and include-directory properties as a side effect for header sets.

## Risks
This file has dense validation logic and several special cases tied to target type, scope, file-set type, and policy `CMP0076`. Incorrect normalization or visibility checks could yield inconsistent file-set metadata or silently wrong include propagation.

## Test/Build Signals
Tests should cover relative-path conversion with old/new `CMP0076`, file-set creation versus reuse, invalid type/name/scope combinations, framework restrictions, header-set include propagation, and custom-target rejection.
