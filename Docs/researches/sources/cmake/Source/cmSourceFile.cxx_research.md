# Research: sources/cmake/Source/cmSourceFile.cxx

## Purpose
Implements `cmSourceFile`, CMake’s mutable model object for source-file identity, properties, language inference, generated-file tracking, and on-disk resolution.

## Important APIs/data structures
Key APIs include `ResolveFullPath`, `GetOrDetermineLanguage`, `SetProperty`, `AppendProperty`, `GetPropertyForUser`, `MarkAsGenerated`, and `GetIsGenerated`. Important internal state includes `cmSourceFileLocation`, `cmPropertyMap`, compile options/definitions/include-directories with backtraces, `FullPath`, `Language`, `Extension`, and generation flags.

## Control flow
Construction seeds `cmSourceFileLocation` and optionally marks the file generated. `ResolveFullPath` calls `FindFullPath` once and then `CheckExtension`. `FindFullPath` branches heavily on generated-file state and policies `CMP0115`, `CMP0118`, and `CMP0163`, probing source/binary directories and known extensions before emitting a fatal error. Property access has computed cases for `LOCATION`, `LANGUAGE`, and `GENERATED`, while compile-related properties are stored separately to preserve backtrace information. `MarkAsGenerated` updates both local state and the global generator’s generated-file table.

## Dependencies
Depends on `cmSourceFileLocation`, `cmMakefile`, `cmGlobalGenerator`, `cmState`, `cmProperty`, `cmList`, `cmListFileBacktrace`, `cmPolicies`, `cmSystemTools`, `cmValue`, and `cmake`.

## Integration points
This class is central to target sources, source-file property commands, generated-file propagation, and language selection. `cmSetPropertyCommand` and `cmSetSourceFilesPropertiesCommand` mutate it directly.

## Risks
Behavior is strongly policy-dependent and mixes local and global generated-file state for compatibility. `GetProperty` uses static strings for assembled list outputs, which is consistent with existing `cmValue` patterns but not thread-friendly. Source-file resolution is intentionally lazy, so callers requesting `LOCATION` or `LANGUAGE` can trigger path commitment and diagnostics.

## Test/build signals
Strong local signals include policy-mode coverage for file extension inference and generated files, resolution between source and binary directories, chained source-file properties, and computed `LOCATION`/`LANGUAGE`/`GENERATED` behavior.
