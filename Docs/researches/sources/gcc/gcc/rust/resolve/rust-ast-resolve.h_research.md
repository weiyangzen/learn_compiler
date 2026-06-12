# Research: sources/gcc/gcc/rust/resolve/rust-ast-resolve.h

## Purpose
This header declares the legacy `Rust::Resolver::NameResolution` facade. It wraps the older resolver implementation behind a singleton-like API and provides a crate-level `Resolve(AST::Crate&)` entry point.

## Important APIs/Data Structures
- `NameResolution::Resolve(AST::Crate&)`: static front door for running AST name resolution.
- `NameResolution::get()`: singleton accessor.
- Private `go(AST::Crate&)`: instance worker used by the static entry point.
- Stored members `Resolver *resolver` and `Analysis::Mappings &mappings` connect the facade to the old global resolver and node mapping tables.

## Control Flow
The intended flow is simple: callers invoke `Resolve(crate)`, the singleton instance is retrieved or created, and `go(crate)` performs the real traversal using the legacy resolver backend. This header only exposes that control surface; the implementation lives elsewhere.

## Dependencies
It includes `rust-name-resolver.h` for the legacy resolver data structures and `rust-hir-map.h` for `Analysis::Mappings`.

## Integration Points
This is the API boundary that older front-end code can call without depending on the detailed `Resolver` and `Scope` types directly. It also marks the namespace split between the old resolver (`Rust::Resolver`) and the new 2.0 resolver code (`Rust::Resolver2_0`).

## Risks
The header exposes global state patterns without showing lifecycle details, so ordering and reentrancy are implicit. Because it coexists with the newer resolver stack, there is a risk of call-site confusion about which resolver path is authoritative.

## Test/Build Signals
This file is declaration-only. There are no local tests, assertions, or inline behavior here; correctness depends on the out-of-line implementation and on integration builds that still exercise the legacy API.
