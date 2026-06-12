# Research: sources/gcc/gcc/rust/ast/rust-ast.h

## Purpose
`rust-ast.h` defines the foundational Rust AST interfaces and shared node infrastructure used throughout the gccrs frontend. It is the common contract layer for identifiers, paths, attributes, statements, items, expressions, patterns, types, macro token trees, macro matches, and the top-level crate container.

## Important APIs/Data Structures
Core utility types include `Identifier`, `Visitable`, `TokenTree`, `MacroMatch`, `Token`, `SimplePathSegment`, `SimplePath`, `Visibility`, and the cloning helpers `reconstruct_base()` and `reconstruct_vec()`. These establish the low-level ownership and visitor patterns shared by the rest of the AST.

The attribute subsystem is defined here through `Attribute`, `AttrInput`, `MetaItemInner`, `AttrInputMetaItemContainer`, and `DelimTokenTree`. The header also defines `MacroInvocData` for macro invocation payloads, `SingleASTNode` as a tagged wrapper for heterogeneous parser results, and `Crate` as the root AST object containing inner attributes and top-level items.

Many abstract base classes live here, including `Stmt`, `Item`, `Expr`, `Pattern`, `Type`, `TypeParamBound`, `GenericParam`, `AssociatedItem`, and `ExternalItem`. Those base types standardize cloning, visitor acceptance, source location retrieval, node ID access, and strip-marking behavior.

## Control Flow
The header itself mostly defines contracts, but its design shapes the frontend’s control flow. Parsing produces concrete subclasses of these base types. Visitor-driven passes enter through `accept_vis()`. Rewriters and desugarers rely on clone and reconstruct helpers to preserve ownership while replacing nodes. Attribute consumers call parse, `cfg`, and stripping APIs through the abstract interfaces declared here.

`SingleASTNode` is especially important for parser control flow because it allows productions to return one of several AST categories without immediate lowering. `Crate` anchors later whole-crate traversals by exposing item vectors and inner attributes.

## Dependencies
The header includes `rust-system.h`, `rust-hir-map.h`, `rust-token.h`, `rust-location.h`, `rust-diagnostics.h`, `rust-keyword-values.h`, and `rust-cloneable.h`. That shows the AST layer is tightly integrated with frontend diagnostics, tokenization, source locations, and the global node-ID mapping system.

## Integration Points
This header is the boundary consumed by parsers, visitors, macro expansion, name resolution, desugaring passes, lowering, and diagnostics. Any pass that manipulates the Rust syntax tree depends on these abstract APIs, especially `accept_vis()`, clone methods, `get_node_id()`, attribute accessors, and source-location helpers.

Because builtin nodes are added through separate headers and implementations, `rust-ast.h` also serves as the extensibility anchor for newer expression kinds such as builtin macro-specific AST nodes.

## Risks
The file is a high-fanout contract surface. ABI-like changes to base class methods, node ownership patterns, or enum discriminants can cascade widely. The AST uses many raw virtual methods plus manual clone implementations, so omissions or inconsistent overrides can silently corrupt rewriting passes.

There is also substantial semantic coupling between seemingly simple containers and global state. For example, many constructors allocate fresh `NodeId`s from `Analysis::Mappings`, meaning clone and reconstruction behavior must preserve frontend invariants around identity.

## Test/Build Signals
Successful compilation of the Rust frontend after changes to this header is necessary but not sufficient because many failures will appear only in downstream visitor passes or parser/desugar behavior. Stronger signals come from parsing and traversing crates that exercise attributes, macro token trees, expressions, patterns, types, and module structures.

The explicit clone and visitor APIs make compiler warnings and vtable errors useful build signals. Runtime invariant checks are mainly expressed through `rust_assert` in implementations that consume these declarations.
