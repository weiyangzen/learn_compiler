# Research: sources/gcc/gcc/rust/hir/rust-ast-lower-base.cc

## Purpose
This file provides the shared implementation backbone for AST-to-HIR lowering in gccrs. It supplies defensive default visitors, common lowering helpers for lifetimes, generics, attributes, patterns, literals, extern blocks, and macro-export bookkeeping.

## Important APIs/Data Structures
The largest APIs are `lower_lifetime`, `lower_loop_label`, `lower_generic_params`, `lower_generic_args`, `lower_self`, `lower_qualifiers`, `handle_outer_attributes`, `lower_tuple_pattern_multiple`, `lower_slice_pattern_has_rest`, `lower_range_pattern_bound`, `lower_literal`, `lower_extern_block`, and `lower_macro_definition`. `Analysis::Mappings` and `Analysis::NodeMapping` are used everywhere to allocate HIR ids, def-ids, reverse mappings, and locations.

## Control Flow
Most `visit` overrides in this file are intentionally fatal or no-op placeholders so specialized lowerers must handle the right AST node kinds; unsupported nodes like macro invocations, try blocks, and for-loops trigger `rust_fatal_error`. Helper functions then implement shared data-path lowering: build HIR mappings, recursively delegate to type/expression/pattern lowerers, and register results in `Analysis::Mappings`. Attribute handling validates the attribute path, dispatches `doc` and `lang` items, and errors on attributes that are known but not consumed by another pass.

## Dependencies
The file depends on type, pattern, and extern-item lowerers; AST and HIR full declarations; attribute-value helpers; diagnostics; and builtin attribute metadata. It also depends heavily on `Analysis::Mappings` and language-item parsing.

## Integration Points
All concrete lowerers in `rust-ast-lower-expr`, `item`, `pattern`, `stmt`, `implitem`, and related headers inherit from this base and reuse its mapping, qualifier, and attribute logic. `lower_extern_block` and `lower_macro_definition` are also shared entry points for both item and statement lowering.

## Risks
This file centralizes many invariants. If a node that should have been desugared earlier reaches one of the fatal visitors, lowering aborts hard. Attribute handling is explicitly incomplete and currently emits “unhandled attribute” errors for known attributes not owned by another pass. Several helpers allocate and register mappings eagerly, so partial lowering failures could leave sparse mapping state. Duplicate field-name checks and invalid ABI detection also happen here, making the file part of semantic validation, not just structural lowering.

## Test/Build Signals
Compile tests for unsupported desugars, invalid ABI strings, duplicate fields, lang items, macro export, tuple/slice pattern lowering, and extern blocks all probe this file. Debug and assertion failures are likely if upstream passes stop desugaring nodes that this base class expects never to see.
