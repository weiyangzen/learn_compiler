# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/stringMap.mli

## Purpose
This interface defines Menhir's standard string-keyed map abstraction and documents the extra helpers layered on top of `Map.S`.

## Important APIs/Data Structures
- It includes `Map.S with type key = string`.
- Additional APIs are `cardinal`, `restrict`, `filter`, `domain`, and `multiple_add`.
- `multiple_add` explicitly targets maps from strings to lists of values.

## Control Flow
- Interface-only file. The comments specify high-level behavior for filtering, domain extraction, and multi-value insertion.

## Dependencies
- Depends on sibling `StringSet.t` in the `restrict` and `domain` contracts.
- Otherwise exposes only standard map types.

## Integration Points
- This is the common map contract used by front-end grammar representations and later analyses.
- The presence of `domain` and `restrict` indicates expected paired use with `StringSet`.

## Risks
- The signature does not expose performance characteristics; callers must know from implementation or conventions that some helpers are linear traversals.

## Test/Build Signals
- The interface is a small extension of `Map.S`, so compatibility and helper semantics are the key regression surface.
