# Research: sources/cargo/src/cargo/util/unhashed.rs

## Purpose
This module defines a wrapper that intentionally removes a field's contribution to hashing and ordering. It lets a larger type carry extra data of type `T` without letting that data affect `Hash`, `Eq`, or `Ord` behavior.

## Important APIs/Data Structures
- `Unhashed<T>(pub T)`: transparent tuple wrapper around any payload type.
- `impl Hash for Unhashed<T>`: no-op hash implementation.
- `impl PartialEq`, `Eq`, `PartialOrd`, `Ord`: all wrapped values compare equal regardless of inner `T`.

## Control Flow
There is no dynamic control flow beyond trait dispatch. Any hash computation involving `Unhashed<T>` skips the inner value entirely. Equality always returns `true`, and ordering always returns `Equal`, so collections and derived trait implementations treat all `Unhashed<T>` instances as equivalent keys from the wrapper's perspective.

## Dependencies
- Only standard library traits from `std::hash` and `std::cmp`.

## Integration Points
- Intended for embedding in other structs whose derived or manual `Hash`/`Eq`/`Ord` implementations should ignore a specific field.
- Useful for cached metadata, diagnostics, or non-identity payloads that must travel with a key type but must not affect deduplication or map/set behavior.

## Risks
- This wrapper is deliberately dangerous if misapplied: putting it on identity-bearing data will cause collisions and equality collapse in hash maps, sets, and ordered containers.
- `PartialOrd` delegates to reversed `other.cmp(&self)` but still yields `Equal` because `Ord::cmp` ignores values; the behavior is coherent but non-obvious at first glance.
- Because all instances compare equal, debugging logic errors caused by accidental use can be difficult.

## Test/Build Signals
- The file is tiny and has no inline tests.
- Its semantics are conveyed almost entirely by the type name, doc comment, and trait implementations, so misuse risk is higher than implementation risk.
- Successful compilation mainly validates trait coherence; behavioral assurance would come from callers' tests, not this module itself.
