# Research: sources/gcc/gcc/rust/parse/rust-parse-error.h

## Purpose
`rust-parse-error.h` centralizes lightweight parser error/result types for the GCC Rust parser. It defines `tl::expected` error payloads that let parsing routines distinguish malformed syntax, recoverable absence, and child-parser failure without immediately collapsing everything into a generic diagnostic.

## Important APIs/Data Structures
- The file defines error carriers in `Rust::Parse::Error`, including `EnumVariant`, `Attribute`, `AttributeBody`, `SimplePathSegment`, `PathIdentSegment`, `AttrInput`, `Item`, `Items`, `Visibility`, `LifetimeParam`, `LoopLabel`, and `Self`.
- Most structs expose `make_*` static factories that return `tl::expected<SuccessType, ErrorType>` already wrapped in `tl::unexpected`.
- `Items` is notable because it can carry partially parsed `std::vector<std::unique_ptr<AST::Item>>` back with a malformed result.
- `EnumVariant` stores an `unexpected_token` pointer for the missing-identifier case, while several others only encode a `Kind` enum.
- File-level enums `Expr`, `StructExprField`, and `Node` provide compact error categories for broader parser subsystems.

## Control Flow
- Parser code includes this header and returns these types directly from subparsers.
- Factory helpers encode specific failure modes at the point of failure, for example missing path vs malformed visibility, or missing attr input vs bad token tree.
- Callers can branch on `error().kind` or enum values to decide whether to recover, stop parsing, or synthesize a partial AST node.
- The type design explicitly distinguishes "not present here" from "hard syntax error" in places like `LoopLabel`, `AttrInput`, and `Self`.

## Dependencies
- Includes `expected.h`, `rust-ast.h`, and `rust-parse-utils.h`.
- Uses `tl::expected`, `tl::unexpected`, `std::unique_ptr`, and `std::vector`.
- Ties error payloads directly to AST success types such as `AST::Attribute`, `AST::Visibility`, `AST::LoopLabel`, and `AST::Param`.

## Integration Points
- This header is shared infrastructure across the templated parser implementation headers in this work item.
- It couples parser control flow to AST node construction by templating each expected result on a specific AST success type.
- Several parser helpers in the attribute, path, expression, and pattern implementations branch explicitly on these error kinds to decide recovery behavior.

## Risks
- The error taxonomy is hand-maintained; adding parser features requires keeping success types, enum kinds, and factory helpers synchronized.
- Some types intentionally encode soft failures as the same wrapper mechanism as hard failures, which makes correct caller-side discrimination essential.
- `EnumVariant` stores raw token pointers in one mode and `nullptr` in others; misuse without checking `kind` can lead to invalid assumptions.
- `class Lifetime` is empty in this header, which suggests an unfinished or placeholder abstraction that may confuse maintainers.

## Test/Build Signals
- No direct tests exist in this header.
- Build-time compatibility is strong because many parser templates instantiate these exact result signatures.
- Regression signals come indirectly from parser behavior: if a caller mishandles a soft-vs-hard distinction, parsing and recovery around attributes, paths, visibility, or expressions will change.
