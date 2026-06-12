# Research: sources/cmake/Source/cmGccDepfileReaderTypes.h

## Purpose
Defines the lightweight data model used to represent the contents of a parsed GCC-style depfile.

## Important APIs/Data Structures
- `cmGccStyleDependency` contains:
  - `rules`: output targets on the left side of depfile rules,
  - `paths`: dependency inputs on the right side.
- `cmGccDepfileContent` is an alias for `std::vector<cmGccStyleDependency>`.

## Control Flow
- This file is purely structural.
- Callers and lexer helpers populate vectors of rules and dependency paths, while higher-level code iterates and rewrites them.

## Dependencies
- Only standard `string` and `vector`.

## Integration Points
- Shared by the lexer helper and the public depfile reader wrapper.
- The simple POD-like shape makes it easy for other build/dependency code to consume parsed depfiles without lexer knowledge.

## Risks
- The representation preserves order but does not encode richer depfile semantics such as continuations or diagnostics; any future need for metadata would require extending this type.
- Callers must tolerate multiple rules per entry because the type does not force a single-target assumption.

## Test/Build Signals
- Build impact is minimal.
- Integration tests should verify that parser and reader users agree on how `rules` and `paths` are populated.
