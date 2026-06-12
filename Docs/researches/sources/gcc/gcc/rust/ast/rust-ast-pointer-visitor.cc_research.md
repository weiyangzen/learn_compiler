# Research: sources/gcc/gcc/rust/ast/rust-ast-pointer-visitor.cc

## Purpose
`rust-ast-pointer-visitor.cc` implements a specialized AST traversal for transformation passes that may need to replace owned child nodes in place. It extends the default visitor pattern with `reseat(...)` hooks over `std::unique_ptr` children.

## Important APIs/data structures
The implementation belongs to `PointerVisitor`, which inherits `DefaultASTVisitor` but overrides visits for nodes whose children are pointer-owned and potentially rewritable. Key mechanics are the `reseat` family for `Expr`, `BlockExpr`, `Stmt`, `Item`, `AssociatedItem`, `ExternalItem`, `Type`, `TypeNoBounds`, and `Pattern`, plus overridden `visit(...)` methods for crate roots, paths, expressions, items, patterns, statements, and types. The file also reuses inherited helpers like `visit_outer_attrs`, `visit_inner_attrs`, and `visit_function_params`.

## Control flow
Traversal is still recursive and syntax-structured, but child dispatch changes when ownership matters. For mutable-owned children, the implementation calls `reseat(ptr)` instead of plain `visit(*ptr)`, allowing subclasses to swap or rewrite nodes while descending. For non-owned or logically stable subobjects, it still uses `visit(...)`. The crate root visits inner attributes first and then reseats each top-level item. Functions, impls, blocks, loops, matches, types, and patterns all recurse in this rewrite-friendly style.

## Dependencies
Direct includes are `rust-ast-pointer-visitor.h`, `rust-ast-visitor.h`, and `rust-ast-full.h`. The implementation depends on the full AST class graph and on all pointer-returning getters such as `get_*_ptr()` across expressions, items, patterns, and types.

## Integration points
This visitor is intended for AST mutation passes such as macro expansion, desugaring, or tree rewriting where replacing child ownership is required. Its relationship to `DefaultASTVisitor` is deliberate: read-only traversals can use the default class, while transformation passes can subclass `PointerVisitor` and override `reseat(...)` for targeted node categories.

## Risks
The file contains several explicit `FIXME` notes, which are the clearest local risk signal. Attribute meta items, generic args, closure parameters, type bounds, `FormatArgs`, and some pattern/type cases may still need reseating or fuller traversal for macro-aware rewriting. Because the file manually lists rewrite behavior for many node kinds, omissions are easy when the AST evolves. There is also a semantic hazard in mixing `visit` and `reseat`: choosing the wrong one can silently make a transform non-recursive or non-replacing.

## Test/build signals
Compilation of this file is a broad interface check on pointer-returning AST APIs. Runtime safety is mostly structural rather than assertion-heavy, so confidence depends on transformation passes exercising these methods. The numerous targeted overrides themselves are a useful signal that the frontend distinguishes read-only traversal from mutation-sensitive traversal.
