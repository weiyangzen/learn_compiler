# Research: sources/gcc/gcc/rust/hir/tree/rust-hir-full-decls.h

## Purpose
`rust-hir-full-decls.h` is a forward-declaration hub for the Rust HIR layer. Its job is to expose names for the full set of HIR node types without pulling in the heavy definitions from all HIR headers. This reduces include churn and breaks dependency cycles across visitors, node interfaces, and other frontend subsystems.

## Important APIs/Data Structures
The file contains only forward declarations, but the declaration list is itself important. It groups declarations by subsystem: core HIR nodes, path nodes, expression nodes, statement nodes, item nodes, pattern nodes, and type nodes. Notable top-level anchors include `Literal`, `Stmt`, `Item`, `Expr`, `Pattern`, `Type`, `GenericParam`, `TraitItem`, `ImplItem`, `Crate`, `PathExpr`, `TypePath`, `QualifiedPath*`, and all major expression/item/pattern/type subclasses.

The breadth of declarations defines the cross-module vocabulary for the HIR layer. Any file that only needs pointers, references, or visitor signatures can include this header instead of the full definitions.

## Control Flow
There is no runtime control flow here. The relevant flow is compile-time dependency control: consumers can declare interfaces against these types first and defer full type knowledge to implementation files. The ordering inside the file also documents conceptual layering: core classes first, then path/expression/item/pattern/type families.

## Dependencies
This file intentionally has almost no dependencies beyond namespace scope and the include guard. That is the point: it is designed to avoid dragging in expensive headers. Its only real dependency is consistency with the actual class/struct definitions in the corresponding concrete HIR headers.

## Integration Points
This header integrates with any part of the frontend that needs HIR names in declarations, especially visitor interfaces, owning pointers declared in other headers, and APIs that accept or return HIR node references. It is also a companion to `rust-hir-full.h`: `rust-hir-full-decls.h` is the lightweight type-name layer, while `rust-hir-full.h` is the heavyweight full-definition layer.

## Risks
Forward-declaration hubs can silently drift from real definitions if classes are renamed, removed, or reorganized elsewhere. Because the file is manually maintained and very broad, omission of a newly added node type can surface as confusing compile errors far away from the actual change. The grouping comments also imply subsystem ownership; if that structure stops matching the codebase, readers can be misled about where definitions live.

## Test/Build Signals
The file has no executable logic and no direct tests. Its build signal is binary: it either remains consistent with the real HIR declarations or causes compile-time failures in consumers. The large declaration list suggests it is a commonly shared dependency whose correctness is primarily validated by successful compilation of the Rust frontend.
