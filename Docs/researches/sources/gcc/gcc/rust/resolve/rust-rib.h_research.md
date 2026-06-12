# Research: sources/gcc/gcc/rust/resolve/rust-rib.h

## Purpose
This header declares the namespace and per-scope name-table primitives used by the new resolver.

## Important APIs/Data Structures
- `enum class Namespace`: `Values`, `Types`, `Labels`, and `Macros`.
- `DuplicateNameError` for insert-time duplicate reporting.
- `Rib::Definition` with separate shadowable, non-shadowable, and globbed node ID vectors plus enum-variant tagging.
- `Rib::Kind` values such as `Module`, `Function`, `TraitOrImpl`, `Prelude`, `Generics`, and `ForwardTypeParamBan`.
- `Rib` constructors and the core `insert(...)`, `get(...)`, and `get_values()` APIs.

## Control Flow
The header defines the semantic categories that later code uses to decide how far lookups may climb and how insertions should merge. A `Rib` represents one lexical boundary, while `Definition` captures the precedence and ambiguity state for a single textual name inside that boundary.

## Dependencies
It depends on system and AST types plus `optional.h` and `expected.h` for result transport.

## Integration Points
`ForeverStack`, `NameResolutionContext`, early import finalization, late binding insertion, and all resolver diagnostics rely on the types declared here.

## Risks
Several comments admit incomplete design, especially around labels and missing namespaces. Because rib kind drives lookup stopping rules elsewhere, adding or reclassifying a kind has non-local semantic impact.

## Test/Build Signals
This is declaration-heavy infrastructure with some inline helpers such as `kind_to_string(...)` and `Definition::get_node_id()`. There are no local tests, so behavior is validated through the implementation and broader resolution tests.
