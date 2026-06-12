# Research: sources/cmake/Source/cmValue.cxx

## Purpose
Implements the semantics behind `cmValue`, CMake's lightweight nullable string-reference wrapper used for variable and property access.

## Important APIs/Data Structures
Defines the shared empty-string storage `cmValue::Empty`, implements classifiers `IsOn`, `IsOff`, `IsNOTFOUND`, and `IsInternallyOn`, comparison overloads against other `cmValue` instances and `cm::string_view`, and the stream insertion operator.

## Control Flow
The boolean classifiers use compact size-based switches to avoid case-normalization and heap work. `IsOff` falls back to `IsNOTFOUND`, which encodes CMake's special `NOTFOUND` and `*-NOTFOUND` semantics. `Compare` handles null-vs-null, null-vs-value, and value-vs-value ordering explicitly before delegating to string comparison.

## Dependencies
Depends on `cmext/string_view` and `cmStringAlgorithms` for suffix checks. Uses only standard I/O and string facilities otherwise.

## Integration Points
This file defines the runtime semantics used across the source tree wherever `cmValue` is returned from `cmMakefile`, `cmState`, or property lookups. The result is a cheap, non-owning adapter around existing `std::string` storage.

## Risks
`cmValue` does not own its pointed-to string, so lifetime correctness is entirely external. Any change to the truthiness rules here would affect broad swaths of CMake-language evaluation, especially cache lookup and `if()`-style option handling.

## Test/Build Signals
The switch-based implementation is deterministic and easy to unit test, but no tests are present in this file. The stream operator and compare overloads are useful ABI and behavior checkpoints during builds.
