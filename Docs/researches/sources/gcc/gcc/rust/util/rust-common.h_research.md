# Research: sources/gcc/gcc/rust/util/rust-common.h

## Purpose
This header collects small Rust-frontend enums that are widely shared across AST, HIR, and analysis code, covering mutability, unsafety, constness, asyncness, defaultness, bound polarity, and function flavor.

## Important APIs/data structures
- Scoped enums: `Mutability`, `Unsafety`, `Const`, `Async`, `Default`.
- Plain enums: `BoundPolarity` and `AsyncConstStatus`.
- Helper `enum_to_str(Mutability mut)` converts `Mutability` to `"Imm"` or `"Mut"`.

## Control flow
- Most content is declarative enum definitions.
- `enum_to_str` is a `switch` with `gcc_unreachable()` as the impossible fallback.

## Dependencies
- Includes `rust-system.h`.

## Integration points
- `BoundPolarity` is used directly by `rust-hir-map.cc` when constructing the built-in marker impl block.
- These enums are likely embedded in many AST/HIR node types and pass APIs to avoid ad hoc booleans.

## Risks
- Only `Mutability` has a stringifier here; analogous helpers for the other enums are absent, so call sites may duplicate formatting logic.
- `BoundPolarity` and `AsyncConstStatus` are unscoped enums, which can increase accidental name collisions compared with the `enum class` types in the same file.

## Test/build signals
- No selftests are included.
- Because this header is broadly shared, enum changes would cause widespread compile fallout if downstream code is not updated.
