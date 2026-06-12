# Research: sources/cmake/Source/cmStandardLevel.h
## Purpose
Provides a tiny value type that represents an abstract language-standard level as an ordered index into a language-specific table.

## Important APIs/Data Structures
`cmStandardLevel` stores one `size_t index_`, exposes it through `Index()`, and defines `operator<` so levels can be ordered by table position.

## Control Flow
There is no dynamic control flow beyond construction and comparison. The class exists to avoid passing raw indexes around the standard-resolution code.

## Dependencies
Only depends on `cmConfigure.h` for portability includes and `size_t`.

## Integration Points
Used heavily by `cmStandardLevelResolver` and its internal `StandardLevelComputer` to represent feature-derived and language-derived standard requirements.

## Risks
The wrapper carries no bounds information, so an invalid index can still be constructed and only fails later when used against a levels table.

## Test/Build Signals
This file is compile-time only; the main signal is that it remains trivially copyable and compatible with ordering-based resolver logic.
