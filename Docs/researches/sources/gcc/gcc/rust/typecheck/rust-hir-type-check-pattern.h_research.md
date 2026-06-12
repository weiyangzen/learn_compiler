# Research: sources/gcc/gcc/rust/typecheck/rust-hir-type-check-pattern.h

## Purpose
`rust-hir-type-check-pattern.h` declares the pattern-typing visitor used for binding/destructuring semantics and a secondary visitor for closure parameter inference.

## Important APIs/Data Structures
- `TypeCheckPattern::Resolve(HIR::Pattern&, TyTy::BaseType*)` types a pattern against an expected parent type.
- The visitor covers all major pattern forms including path, struct, tuple-struct, wildcard, tuple, literal, range, identifier, qualified path, reference, slice, and alternation.
- Private helpers `typecheck_range_pattern_bound` and `emit_pattern_size_error` capture common diagnostics and sub-resolution.
- The class stores `parent` and `infered` pointers to relate the current pattern back to its expected type.
- `ClosureParamInfer::Resolve(HIR::Pattern&)` exposes closure-specific inference without an externally supplied parent.

## Control Flow
The header makes the split clear:
- `TypeCheckPattern` is expectation-driven and validates a pattern against a known type.
- `ClosureParamInfer` is inference-driven and is meant for closure parameters where the type may need to be synthesized from pattern shape.
Both are implemented as HIR visitors, so every supported pattern form gets a dedicated dispatch hook.

## Dependencies
- `TypeCheckBase` for shared context and type utility access.
- `HIR::HIRPatternVisitor` for traversal.
- TyTy types via the base header.

## Integration Points
This interface is called from statement checking (`let`), function and method parameter typing, match-arm analysis, and closure typing. Because it inserts pattern result types into the shared context, later expression resolution can look up local bindings introduced by patterns.

## Risks
- The closure inference path shares the same visitor surface but a different semantic goal; mismatched implementations between the two classes could create inconsistencies between ordinary bindings and closure parameters.
- The API exposes raw `TyTy::BaseType*` everywhere, so callers must respect context ownership/caching rules.
- Support for qualified path patterns exists in the interface but may not be complete in the implementation, making the declaration broader than actual language coverage.

## Test/Build Signals
No direct tests or build hooks are present, but the breadth of the visitor interface indicates pattern coverage is expected to be extensive. The dedicated closure helper is a specific signal that closures require separate tests beyond ordinary match and let patterns.
