# Research: sources/gcc/gcc/rust/util/rust-lang-item.h

## Purpose
This header declares the enum and conversion API for Rust lang items, which are the compiler-known named hooks used to connect language constructs to library definitions.

## Important APIs/data structures
- `class LangItem` with large `enum class Kind` covering:
  - arithmetic/bitwise traits
  - assignment traits
  - deref/index/range items
  - marker and function traits
  - primitive type/runtime/lang support items
  - `Option`/`Result` variants
  - iterator and try machinery
  - structural equality and discriminant helpers
  - `MANUALLY_DROP`
- Static members:
  - `lang_items` bimap
  - `Parse`, `ToString`, `PrettyString`
  - operator conversion helpers
  - `IsEnumVariant`
- `std::hash<Rust::LangItem::Kind>` specialization for GCC 4.8 compatibility.

## Control flow
- The header itself is declarative, but the API design shows two main usage patterns:
  - parse or print lang-item names via the bimap
  - convert parsed operators into lang-item keys for later lookups.

## Dependencies
- Includes `rust-system.h`, `rust-operators.h`, `optional.h`, and `bi-map.h`.

## Integration points
- `Mappings` in `rust-hir-map.h` stores both `DefId` and `NodeId` entries keyed by `LangItem::Kind`.
- Any trait-based lowering path that needs a library item corresponding to syntax should use this enum rather than raw strings.

## Risks
- The enum is long and version-sensitive; comments already note that it needs cleanup and alignment with upstream Rust.
- The header mixes language-library concepts from different Rust eras, so unsupported or obsolete items may linger.

## Test/build signals
- No tests are embedded.
- The `hash` specialization is a compatibility signal that this type is intended for use in unordered containers across older GCC versions.
