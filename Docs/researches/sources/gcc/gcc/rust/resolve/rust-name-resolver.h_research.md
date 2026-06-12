# Research: sources/gcc/gcc/rust/resolve/rust-name-resolver.h

## Purpose
This header declares the legacy resolver data structures used by the older AST name-resolution path.

## Important APIs/Data Structures
- `Resolver::Rib` with `ItemType` categorization, canonical-path maps, declaration locations, references, and declaration-type maps.
- `Scope` with a raw-pointer `stack` of ribs and APIs for insert, lookup, iteration, push, pop, and reference tracking.
- `Resolver` singleton with APIs for resolved-name/type/misc mapping.

## Control Flow
Clients build a stack of `Rib` objects per scope, insert canonical paths into the current rib, and perform outer-scope lookup by iterating the stack from the back. The singleton `Resolver` is intended to expose final resolution maps globally.

## Dependencies
The header depends on system types, canonical-path support, HIR mappings, and type-checking headers.

## Integration Points
It is the direct dependency of `rust-ast-resolve.h` and therefore marks the public surface of the legacy resolver. It also provides canonical-path primitives that newer code still references in the new canonical-path context.

## Risks
The API exposes raw ownership (`std::vector<Rib*>`, `pop()` returning `Rib*`) and a singleton with no visible storage details in the header. Because the newer resolver uses different abstractions, this header can easily become a maintenance trap if both systems evolve independently.

## Test/Build Signals
This file is declarations only. The presence of resolver-wide mapping methods suggests a complete API, but the implementation shows some of them are still stubs.
