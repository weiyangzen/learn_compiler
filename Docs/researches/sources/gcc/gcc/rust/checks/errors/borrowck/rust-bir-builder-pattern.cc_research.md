# Research: sources/gcc/gcc/rust/checks/errors/borrowck/rust-bir-builder-pattern.cc

## Purpose
- Implements pattern-binding lowering for `let`, parameter destructuring, and other binding sites that must introduce BIR variables from composite values.
- Walks HIR patterns and maps them onto `PlaceDB` paths, declared locals, and optional type/region context.

## Important APIs/Data Structures
- `PatternBindingBuilder::visit_identifier` declares variables, optionally as references, and assigns the initializer place when present.
- `SavedState` preserves and restores recursive builder state such as `init` and `regions`.
- `visit(ReferencePattern)`, `visit(SlicePattern)`, `visit(StructPattern)`, `visit(TuplePattern)`, and `visit(TupleStructPattern)` project through the current initializer using `Place::DEREF`, `Place::INDEX`, or `Place::FIELD`.
- `visit_tuple_fields` centralizes tuple-field traversal and associated type/region rebinding.

## Control Flow
- The builder starts with an optional initializer place and type annotation.
- Recursive visits progressively rewrite `init` to refer to a subplace of the original value, then descend into child patterns.
- Identifier leaves declare variables and optionally emit assignments from the current subplace.
- Tuple and struct patterns compute field indices, adjust `type_annotation` and `regions`, and recurse in declaration order.
- Alternative patterns are explicitly rejected with `rust_sorry_at`.

## Dependencies
- Includes `rust-bir-builder-pattern.h`.
- Uses `PlaceDB` path creation, type lookups, and region binding helpers inherited from `AbstractBuilder`.
- Depends on HIR pattern classes and `TyTy` tuple, slice, reference, and ADT metadata.

## Integration Points
- Invoked by `ExprStmtBuilder::visit(LetStmt)` and by the top-level `Builder` when destructuring function parameters.
- Shapes how destructured bindings appear in BIR, which directly affects later move/use/drop fact collection.

## Risks
- Region propagation is selective and partly optional; incorrect rebinding in nested destructuring could distort borrow facts.
- Slice patterns intentionally collapse all indices to the same logical place for borrow checking, which is a simplification that may lose precision.
- `AltPattern` is unsupported, limiting borrow-check coverage for valid Rust pattern syntax.

## Test/Build Signals
- `rust_assert` guards around ADT and field lookup assumptions provide useful debug-build validation.
- The file includes no standalone tests; practical validation depends on destructuring-heavy borrow-check scenarios compiling and producing correct diagnostics.
