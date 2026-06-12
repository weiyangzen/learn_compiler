# Research: sources/cmake/Source/cmDefinitions.cxx

## Purpose
Implements scoped variable-definition storage for the CMake language. The file handles lookup through nested scopes, local caching of inherited results, closure materialization, and explicit unset tracking.

## Important APIs/Data Structures
- Static sentinel `cmDefinitions::NoDef` represents "not found".
- `GetInternal(key, begin, end, raise)` performs recursive lookup across a `cmLinkedTree` stack.
- Public operations: `Get`, `Raise`, `HasKey`, `MakeClosure`, `ClosureKeys`, `Set`, and `Unset`.
- Uses `Map` entries keyed by `cm::String` with `Def` values carrying optional string content.

## Control Flow
Lookup walks the current scope first, then recursively searches parent scopes. `Raise` repeats the search with memoization enabled so a found parent value is cached locally. Closure-building walks outward through scopes, preserving first-binding semantics and remembering explicit unsets so shadowed undefined values are not reintroduced.

## Dependencies
Relies on `cmDefinitions.h`, `cmLinkedTree`, `cm::String`, `cmValue`, and unordered containers. Assertions enforce that scope iteration ranges are non-empty.

## Integration Points
This is part of CMake's variable environment model. Callers use it to resolve definitions in nested directory/function/macro scopes and to snapshot closures for downstream evaluation or serialization.

## Risks
The recursion assumes a valid begin/end range and can misbehave if callers pass an empty stack. `Raise` caches negative or empty definitions exactly as found, so callers must understand that local state may change after reads.

## Test/Build Signals
The behavior is deterministic and branch-heavy, making it suitable for unit tests around shadowing, unset propagation, closure contents, and memoized lookups.
