# Research: sources/gcc/gcc/rust/hir/tree/rust-hir-literal.h

## Purpose
`rust-hir-literal.h` defines the compact value object used to represent literals in HIR. It is shared by expression and pattern nodes that need a typed literal payload without duplicating storage logic.

## Important APIs/Data Structures
The central data structure is `HIR::Literal`, a small struct containing `value_as_string`, a `LitType` enum, and a `PrimitiveCoreType` type hint. `LitType` distinguishes character, string, byte, byte string, integer, float, and boolean literals. The struct offers lightweight accessors (`as_string`, `get_lit_type`, `get_type_hint`), a constructor, a factory for an error sentinel (`create_error`), a mutator for the literal kind, an `is_error` check, and an equality helper `is_equal`.

## Control Flow
This file is entirely data-centric. The only meaningful control flow is sentinel-based: `create_error` constructs an invalid literal with an empty string and unknown core type, and `is_error` checks that same sentinel condition. Equality compares all three stored fields. There is no parsing or evaluation logic in this file; it is purely a carrier object.

## Dependencies
The header includes `rust-token.h`, which supplies `PrimitiveCoreType`. Beyond that, it depends only on standard string support and namespace context. The minimal dependency footprint is appropriate for a small shared value type.

## Integration Points
The comment explicitly states that `Literal` is used in `LiteralExpr` and `LiteralPattern`, making it a bridge between expression and pattern HIR. Its string payload and type hint are likely consumed later by constant folding, diagnostics, or lowering stages, while the sentinel error form allows callers to propagate invalid literal states without immediately failing.

## Risks
The type stores the raw literal spelling as a string rather than a normalized numeric/typed payload, so downstream code must interpret it consistently. `is_error` treats the empty string as the entire invalid-state marker; that is simple, but it means the design relies on empty-string literals never being a valid encoded payload in this representation. `is_equal` takes a non-const reference, which is unnecessarily restrictive for a pure comparison API.

## Test/Build Signals
No tests are present in the file. The build signal is that it is intentionally tiny and header-only, making it likely to be included widely. Its sentinel-based error API and its shared use across expressions and patterns suggest that correctness would normally be exercised indirectly through higher-level HIR tests rather than directly here.
