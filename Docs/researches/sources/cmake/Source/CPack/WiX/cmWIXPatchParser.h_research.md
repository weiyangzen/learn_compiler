# Research: sources/cmake/Source/CPack/WiX/cmWIXPatchParser.h

## Purpose
Declares the WiX patch-file parser and its in-memory node model.

## Important APIs/Data Structures
- Abstract `cmWIXPatchNode` with `TEXT` and `ELEMENT` variants.
- `cmWIXPatchText` stores literal text content.
- `cmWIXPatchElement` stores name, child nodes, and attribute map.
- `cmWIXPatchParser` owns parser state, validation status, fragment map reference, and element stack.

## Control Flow
The header makes the parser explicitly stateful, with `ParserState` values for root and fragment contexts. Fragment storage is caller-owned through a referenced map.

## Dependencies
Depends on `cmXMLParser`, logging, and STL ownership containers.

## Integration Points
Forms the parsing half of the WiX patch subsystem; `cmWIXPatch` uses its fragment map directly.

## Risks
The exposed node model is tree-based and mutable during parsing, so any future changes in fragment semantics need coordinated updates in both parser and patch applicator.

## Test/Build Signals
Header-level structural signal. Runtime confidence requires parser behavior tests.
