# Research: sources/gcc/gcc/rust/resolve/rust-rib.cc

## Purpose
This file implements the 2.0 resolver's `Rib` container and its nested `Definition` representation. It is the per-scope name table used by the forever-stack resolver.

## Important APIs/Data Structures
- `Rib::Definition` constructors and factories: `Shadowable(...)`, `NonShadowable(...)`, and `Globbed(...)`.
- `Definition` query helpers: `is_ambiguous()`, `is_variant()`, `get_node_id()`, and `to_string()`.
- `DuplicateNameError` constructor.
- `Rib` constructors plus `insert(...)`, `get(...)`, and `get_values()`.

## Control Flow
`Rib::insert(...)` merges a new definition into the per-name entry, keeping separate vectors for shadowable, non-shadowable, and globbed IDs. Duplicate checks reject re-inserting the same ID and reject conflicting additional non-shadowable entries, while allowing globbed or shadowable accumulation where the policy permits it. Later lookups return the combined `Definition`, and callers interpret ambiguity through `is_ambiguous()`.

## Dependencies
The file depends on `rust-rib.h` and the new resolver context header for related types and diagnostics.

## Integration Points
Every namespace stack in `NameResolutionContext` ultimately stores names in these ribs. Import finalization, pattern binding insertion, path resolution, and ambiguity diagnostics all depend on the exact merge semantics implemented here.

## Risks
The merge policy is subtle: ambiguity is encoded structurally rather than by emitting errors at insert time, and enum variants are tagged so some callers can skip them. Any change to insertion ordering or to the three-vector representation can alter name-resolution precedence in non-obvious ways.

## Test/Build Signals
The file uses assertions but no local tests. Its `to_string()` helper and clear factory methods make debugging easier, which is useful because semantic regressions here are otherwise hard to inspect.
