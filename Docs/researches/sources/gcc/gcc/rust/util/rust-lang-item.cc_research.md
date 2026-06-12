# Research: sources/gcc/gcc/rust/util/rust-lang-item.cc

## Purpose
This file implements the Rust frontend’s mapping between Rust lang-item strings and the internal `LangItem::Kind` enum, plus helper conversions from operator enums to their corresponding lang items.

## Important APIs/data structures
- `LangItem::lang_items` is a `BiMap<std::string, LangItem::Kind>` containing builtin mappings for operators, marker traits, primitive/runtime items, enum variants, iterator items, try machinery, and structural equality markers.
- Lookup and formatting helpers:
  - `Parse`
  - `ToString`
  - `PrettyString`
- Operator conversion helpers:
  - `OperatorToLangItem`
  - `CompoundAssignmentOperatorToLangItem`
  - `NegationOperatorToLangItem`
  - `ComparisonToLangItem`
  - `ComparisonToSegment`
- `IsEnumVariant` identifies the subset of lang items corresponding to enum variants.

## Control flow
- `Parse` asks the bidirectional map for a string lookup and returns the optional result directly.
- `ToString` performs reverse lookup and extracts the value with `.value()`, assuming the enum is known.
- Operator conversion helpers are `switch` statements that translate frontend operator enums into lang-item kinds and end in `rust_unreachable()` for impossible values.
- `ComparisonToSegment` maps comparison operators to method names such as `eq`, `ne`, `gt`, `lt`, `ge`, `le`.
- `IsEnumVariant` checks membership in a static `std::set`.

## Dependencies
- Includes `rust-lang-item.h` and `rust-system.h`.
- Depends on the `BiMap` abstraction and operator enums from `rust-operators.h`.

## Integration points
- Lang-item registration and lookup in `rust-hir-map.cc` use these `Kind` values as keys.
- Trait resolution, overloaded operator lowering, and code generation can translate parsed operators into specific lang-item lookups through this file.
- Pretty-printing as `#[lang = "..."]` supports diagnostics and debugging.

## Risks
- The file is explicitly tied to a Rust 1.49-era view of lang items and includes comments noting version sensitivity.
- `ToString` assumes reverse lookup succeeds; if the table and enum drift, it will throw/assert through the optional access path.
- Unsupported future operators or lang items require manual updates in multiple switch statements and the bimap initializer.

## Test/build signals
- The comments contain multiple upstream and issue references documenting maintenance debt.
- No dedicated selftests are embedded.
- Integration tests that depend on operator traits or lang items are the main correctness signal.
