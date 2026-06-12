# Research: sources/gcc/gcc/rust/hir/tree/rust-hir-pattern.h

## Purpose
This header defines the concrete HIR pattern nodes used by the GCC Rust frontend. It covers literal, identifier, wildcard, range, reference, struct, tuple-struct, tuple, slice, and alternation patterns, plus the helper containers that represent substructure inside those patterns.

## Important APIs/Data Structures
`LiteralPattern`, `IdentifierPattern`, and `WildcardPattern` cover the simplest pattern forms and store `Analysis::NodeMapping`, `location_t`, and any payload such as literals or subpatterns.
`RangePatternBound` and its literal/path/qualified-path subclasses model the two endpoints of a range pattern without baking the endpoint representation into `RangePattern` itself.
`ReferencePattern` wraps another `Pattern` with mutability metadata for `&` and `&mut`.
`StructPatternField` plus its tuple-pattern, identifier-pattern, and bare-identifier variants represent field-level matching within struct patterns.
`StructPatternElements` is the owned vector wrapper for struct fields and optional rest syntax.
`PatternItems` is the shared base for tuple-struct, tuple, and slice element lists; each family then has `NoRest` and `HasRest` variants storing owned `Pattern` vectors.
`StructPattern`, `TupleStructPattern`, `TuplePattern`, `SlicePattern`, and `AltPattern` are the high-level concrete pattern nodes used by match/let/while-let code.

## Control Flow
Most runtime behavior is clone- and traversal-oriented. Constructors take ownership of child patterns, copy constructors and assignments deep-copy child vectors through `clone_pattern`, and `accept_vis` routes nodes into full or pattern-specific visitors.
Container classes such as `StructPatternElements`, `TupleStructItemsHasRest`, `TuplePatternItemsNoRest`, and `SlicePatternItemsHasRest` preserve ordering, which is semantically significant for Rust destructuring.
`to_string` methods provide the textual reconstruction used by diagnostics and debug output, while `get_pattern_type` gives a compact runtime category.

## Dependencies
The header depends on `rust-hir-pattern-abstract.h` for the base class, `rust-common.h` for common frontend types such as `Mutability` and identifiers, `rust-hir-literal.h` for literal storage, and `rust-hir-path.h` for path-backed and qualified-path-backed pattern bounds and struct/tuple-struct paths.

## Integration Points
`LetStmt`, `MatchExpr`, `WhileLetLoopExpr`, closure parameters, and other destructuring contexts use these nodes.
Path-based patterns integrate directly with `PathInExpression` and `QualifiedPathInExpression`, so name resolution and pattern analysis share the same path representation.
`DefaultHIRVisitor` in `rust-hir-visitor.cc` depends on the internal container split here to recurse through lower and upper rest slices, field patterns, and alternation branches.

## Risks
This file has many deep-copy implementations over `unique_ptr` vectors; assignment operators that do not clear existing storage before `reserve`/`push_back` can accumulate stale entries if reused incorrectly.
Several accessors assume child pointers are non-null after construction. Error-state or partially built nodes could violate that assumption and crash visitors.
The pattern surface is broad, so any new pattern kind requires parallel changes to `PatternType`, visitors, stringification, and traversal.
Rest-pattern modeling is structurally explicit rather than normalized, which helps fidelity but increases the number of variants consumers must handle.

## Test/Build Signals
There are no file-local tests. Strong build signals come from compiling visitor implementations and any code that clones or traverses patterns.
Pattern traversal in `rust-hir-visitor.cc` is a practical validation surface because it touches almost every owned child path declared here.
