# Research: sources/gcc/gcc/rust/ast/rust-pattern.h

## Purpose
`rust-pattern.h` declares the Rust pattern AST hierarchy. It covers literal, binding, wildcard, rest, range, reference, struct, tuple-struct, tuple, grouped, slice, alternation, and macro-invocation-compatible pattern forms, along with the helper base classes needed to share cloning and visitation behavior.

## Important APIs/data structures
- Primitive pattern nodes are `LiteralPattern`, `IdentifierPattern`, `WildcardPattern`, `RestPattern`, `RangePattern`, and `ReferencePattern`.
- Range support is factored into abstract `RangePatternBound` plus `RangePatternBoundLiteral`, `RangePatternBoundPath`, and `RangePatternBoundQualPath`, with `RangeKind` describing inclusive/exclusive/ellipsis syntax.
- Struct patterns are decomposed into `StructPatternField` and its concrete subclasses, `StructPatternElements`, and `StructPattern`.
- Shared sequence abstractions use `PatternItems` and specialized subclasses for tuple-struct items, tuple items, and slice items, each with rest and no-rest variants.
- Higher-level composites include `TupleStructPattern`, `TuplePattern`, `GroupedPattern`, `SlicePattern`, and `AltPattern`.
- Forward declarations of `Path`, `PathInExpression`, `QualifiedPathInExpression`, and `MacroInvocation` show that patterns can embed path-based names and macro invocations.

## Control flow
- Each concrete node allocates a `NodeId` during construction and implements `clone_pattern_impl()` or the corresponding helper clone method.
- Optional child ownership is represented with `Cloneable<std::unique_ptr<...>>` in several places, which allows copying while preserving unique ownership semantics.
- `mark_for_strip()` is defined on strip-capable substructures like `StructPatternField*`, typically by nulling a required pointer or blanking an identifier.
- Accessors generally assert required state (`rust_assert`) before returning mutable references to nested children.
- The hierarchy is intentionally decomposed so parser code can preserve exact Rust surface distinctions such as tuple rest placement or path-qualified range bounds.

## Dependencies
- The header includes the AST base layer, path support, and the `rust-cloneable.h` helper.
- It depends on shared AST concepts such as `Pattern`, `Literal`, `Identifier`, `Attribute`, `ASTVisitor`, and `NodeId` mapping support.
- Path-based pattern bounds connect this file tightly to `rust-path.h`.

## Integration points
- The parser constructs these nodes directly when reading match arms, `let` bindings, destructuring parameters, and pattern-based control flow.
- Name binding and type checking rely on the distinction between identifier bindings, path patterns, rest markers, and reference patterns.
- Macro expansion integrates because `MacroInvocation` can later satisfy `Pattern::Kind::MacroInvocation`.
- Diagnostics and AST dumps depend on the matching `as_string()` implementations in `rust-pattern.cc`.

## Risks
- Many APIs expose mutable references to internal vectors and owned children, so downstream passes can mutate patterns into invalid states outside constructors.
- Several invalid/error states are implicit null-or-empty conditions rather than dedicated types, which pushes correctness onto callers and visitor code.
- The hierarchy is large and repetitive; any new Rust pattern feature likely requires touching multiple abstract and concrete classes to keep cloning, visitation, and strip behavior aligned.
- `GroupedExpr` appearing in this header is structurally surprising inside a pattern file and increases cross-domain coupling between expression and pattern handling.

## Test/build signals
- Compile-time signals are strong because these declarations participate in parser, visitor, and lowering code.
- Good regression tests are destructuring patterns with rest placement, path-qualified range bounds, grouped patterns, slice patterns, and alternative patterns.
- Clone and strip behavior deserve dedicated tests because many classes own nested `unique_ptr` state and define custom invalidation rules.
