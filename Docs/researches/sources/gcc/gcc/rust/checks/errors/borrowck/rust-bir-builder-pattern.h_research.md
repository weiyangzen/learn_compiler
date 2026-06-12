# Research: sources/gcc/gcc/rust/checks/errors/borrowck/rust-bir-builder-pattern.h

## Purpose
- Declares the pattern-binding builder used to lower HIR patterns into BIR variable declarations and subplace projections.
- Defines the public and recursive API for destructuring at borrow-check lowering time.

## Important APIs/Data Structures
- `PatternBindingBuilder` inherits from `AbstractBuilder` and `HIR::HIRPatternVisitor`.
- State fields `init`, `type_annotation`, and `regions` describe the current value being destructured and any typing context available to the builder.
- Nested `SavedState` snapshots recursive state so child pattern visits can temporarily rewrite it and restore afterward.
- Public API is `go(HIR::Pattern&)`, with specialized handlers for identifiers, references, slices, alternatives, structs, tuples, and tuple structs.

## Control Flow
- The visitor API defines a recursive descent over pattern structure.
- `visit_tuple_fields` is the central helper for ordered field traversal and state rewriting.
- Non-binding pattern forms such as literals and ranges are present only as no-op overrides because this builder concerns bindings, not match validation.

## Dependencies
- Includes `rust-bir-builder-internal.h`, `rust-bir-free-region.h`, and `rust-tyty-variance-analysis.h`.
- Depends on HIR pattern node types, `tl::optional`, and the common builder services from the internal header.

## Integration Points
- Used by `rust-bir-builder.h` for parameter handling and by `ExprStmtBuilder` for `let` statements.
- The split between this binding builder and other pattern-validation logic keeps binding-specific BIR generation separate from future match checking.

## Risks
- Because many pattern node kinds are intentionally ignored here, callers must ensure this builder is only used where binding semantics are sufficient.
- The optional state model is flexible but makes it easy to call the builder in an under-specified context if future code is careless.

## Test/Build Signals
- The visitor declaration set is a good indicator of which pattern forms the borrow-check lowering layer is prepared to bind.
- Interface changes in HIR pattern classes will fail compilation here, which is a useful maintenance signal.
