# Research: sources/gcc/gcc/rust/hir/tree/rust-hir-pattern-abstract.h

## Purpose
This header defines the abstract HIR pattern base class. It establishes the common interface that every concrete Rust pattern node must implement so pattern matching, lowering, and visitor traversal can treat all patterns uniformly.

## Important APIs/Data Structures
`Pattern` derives from `Node` and `FullVisitable`, sets `BaseKind` to `PATTERN`, and defines the canonical `PatternType` enum covering path, literal, identifier, wildcard, range, reference, struct, tuple-struct, tuple, grouped, slice, and alternation patterns.
The core polymorphic surface is `clone_pattern`, `to_string`, `accept_vis(HIRPatternVisitor&)`, `get_mappings`, `get_locus`, and `get_pattern_type`.
`to_debug_string` standardizes debug rendering by appending `Analysis::NodeMapping` data to the normal textual form.

## Control Flow
Control flow in this file is interface-driven. Concrete subclasses override the pure virtual methods, and consumers call through the base pointer when cloning, rendering diagnostics, fetching source location, or dispatching to pattern visitors. `clone_pattern` centralizes ownership transfer by wrapping the raw `clone_pattern_impl` result in `unique_ptr`.

## Dependencies
The header depends on `rust-hir-visitable.h` and `rust-hir-visitor.h` for visitor contracts, `rust-hir-node.h` for the shared HIR node base, and `rust-system.h` for location and utility types.

## Integration Points
Every concrete pattern in `rust-hir-pattern.h` and path-backed pattern in `rust-hir-path.h` must satisfy this interface.
Statement nodes such as `LetStmt`, expression forms such as `while let` and `match`, and default visitor traversal all consume patterns through this abstraction.
`PatternType` is the lightweight runtime tag for downstream code that needs classification without relying on C++ RTTI.

## Risks
The base class assumes all subclasses correctly implement cloning and visitor dispatch; any omission creates ownership bugs or traversal gaps that compile but fail semantically.
`PatternType` must stay synchronized with the actual set of concrete pattern classes; adding a new pattern without extending the enum or visitors would produce incomplete handling.

## Test/Build Signals
This file is pure interface code, so build signals come from successful compilation of all concrete pattern subclasses and visitors.
Traversal-heavy components are the likely regression detectors because they exercise `accept_vis`, `get_pattern_type`, and deep-clone behavior across many pattern kinds.
