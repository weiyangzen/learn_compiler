# Research: sources/gcc/gcc/rust/util/rust-attributes.cc

## Purpose
This file defines the frontend’s builtin-attribute registry and a few common attribute helpers, including recognition, pass ownership, outer-attribute validation, and string-literal extraction.

## Important APIs/data structures
- Static builtin table `__definitions[]` maps attribute names to `CompilerPass` handlers such as `EXPANSION`, `NAME_RESOLUTION`, `HIR_LOWERING`, `STATIC_ANALYSIS`, `TYPE_CHECK`, `CODE_GENERATION`, and `EXTERNAL`.
- Static set `__outer_attributes` names attributes allowed in outer position.
- `Attributes::is_known`, `Attributes::valid_outer_attribute`, and `Attributes::extract_string_literal`.
- `BuiltinAttributeMappings` owns a `std::map<std::string, const BuiltinAttrDefinition>` and exposes singleton access with `get()` plus `lookup_builtin`.
- Free function `lookup_builtin(const AST::Attribute &attribute)` resolves single-segment attribute paths into builtin definitions.

## Control flow
- Startup of the singleton lazily allocates `BuiltinAttributeMappings` and fills its map from `__definitions`.
- `Attributes::is_known` asks the singleton for the attribute name and checks `BuiltinAttrDefinition::is_error()`.
- `valid_outer_attribute` is a straightforward set-membership test.
- `extract_string_literal` performs a sequence of structural AST checks: attribute has input, input kind is `LITERAL`, the literal is `STRING` or `RAW_STRING`, then returns `as_string()`; otherwise it yields `tl::nullopt`.
- `lookup_builtin(AST::Attribute)` first rejects multi-segment paths, then looks up the only segment name.

## Dependencies
- Includes `rust-attributes.h`, `rust-ast.h`, `rust-ast-full.h`, and `rust-attribute-values.h`.
- Depends on `AST::Attribute`, `AST::AttrInput`, `AST::AttrInputLiteral`, and `AST::Literal`.
- Uses `tl::optional` from `optional.h`.

## Integration points
- Acts as the shared attribute-metadata layer for later passes: expansion, name resolution, HIR lowering, type checking, static analysis, and code generation all rely on the `CompilerPass` classification.
- Attribute-specific logic elsewhere can reuse `extract_string_literal` instead of re-parsing AST input nodes.
- The builtin table references Rust and `rustc_*` attributes, so this file is a policy bridge between source syntax and frontend pass scheduling.

## Risks
- The builtin table is hand-maintained and already contains TODO/FIXME notes; unsupported attributes can be classified incorrectly or not at all.
- `BuiltinAttributeMappings::get()` leaks its singleton instance intentionally, which is common for process-lifetime compiler state but still means no teardown.
- `lookup_builtin` only recognizes single-segment paths, so namespaced external attributes are intentionally excluded from builtin handling.
- `extract_string_literal` trusts the `AttrInput` cast after checking the tag; if AST invariants drift, this function becomes brittle.

## Test/build signals
- Comments cite the upstream Rust builtin attribute source and an open gccrs issue for `target_feature`, which is a maintenance signal.
- No dedicated selftests are embedded here.
- Expected validation comes from parser/semantic tests covering known attributes and from downstream failures when pass ownership is wrong.
