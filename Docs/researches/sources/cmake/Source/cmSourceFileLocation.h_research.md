# Research: sources/cmake/Source/cmSourceFileLocation.h

## Purpose
Declares the helper class that records partial knowledge about a source-file path reference.

## Important APIs/data structures
Defines `cmSourceFileLocation` with ambiguity queries, directory/source-tree promotion methods, path/name getters, full-path composition, and a `Matches` operation for reconciling two references.

## Control flow
The header expresses a deliberately incremental model: source locations start potentially ambiguous and accumulate knowledge over time as more concrete references are observed.

## Dependencies
Depends on `cmSourceFileLocationKind` and forward-declares `cmMakefile`.

## Integration points
This class is embedded directly inside `cmSourceFile`, so it is part of the core source-identity machinery used across the interpreter and generators.

## Risks
Because it encodes historical loose matching semantics, interface changes can impact correctness of source-file lookup in subtle ways. The mutable ambiguity model also means equality is not a trivial value comparison.

## Test/build signals
The presence of explicit ambiguity accessors and matching APIs suggests direct unit-style tests are appropriate where available.
