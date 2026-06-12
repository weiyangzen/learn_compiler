# Research: sources/gcc/gcc/m2/gm2-compiler/Output.def

## Purpose
`Output` provides a simple redirected-output abstraction for compiler-generated text. It centralizes whether output goes to a file or an in-memory buffer.

## Important APIs/data structures
The interface includes file-oriented control (`Open`, `Close`), primitive writes (`Write`, `WriteString`, `WriteS`, `KillWriteS`, `WriteKey`, `WriteLn`, `WriteCard`), and buffered redirection (`StartBuffer`, `EndBuffer`). It depends on `NameKey.Name` and `DynamicStrings.String`.

## Control flow
Callers either open an output file and write incrementally, or start a buffer, write through the same API, and retrieve the accumulated `String` with `EndBuffer`. `KillWriteS` is an ownership-transfer convenience for dynamic strings that should be freed after emission.

## Dependencies
The definition imports `NameKey.Name` and `DynamicStrings.String`. Hidden dependencies include the lower-level file I/O implementation and string-allocation policy.

## Integration points
This module is a likely shared dependency for generated reports, SWIG output, dumps, and any diagnostic or code-generation path that needs a uniform text sink.

## Risks
Buffered and file-backed modes share one write API, so misuse of `StartBuffer`/`EndBuffer` boundaries could redirect output unexpectedly. Ownership-sensitive helpers like `KillWriteS` also make lifetime mistakes possible.

## Test/build signals
The explicit buffer lifecycle is the strongest signal. Validation should cover writing to files, collecting buffered output, correct key/string rendering, and correct cleanup after `Close` or `EndBuffer`.
