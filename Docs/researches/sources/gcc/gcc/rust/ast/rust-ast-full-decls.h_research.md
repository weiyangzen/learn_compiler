# Research: sources/gcc/gcc/rust/ast/rust-ast-full-decls.h

## Purpose
`rust-ast-full-decls.h` is the forward-declaration index for the Rust AST. It exists to let other headers refer to AST node types without pulling in every full definition, reducing include depth and circular-dependency pressure.

## Important APIs/data structures
The file contains no functions or classes with behavior; its payload is the long list of forward declarations grouped by originating header family: `rust-ast.h`, `rust-path.h`, `rust-expr.h`, `rust-stmt.h`, `rust-item.h`, `rust-macro.h`, `rust-pattern.h`, and `rust-type.h`. It declares both classes and small structs/enums such as `Literal`, `Crate`, `ClosureParam`, `MatchArm`, `Visibility`, `GenericArgs`, `TypePathFunction`, and many more.

## Control flow
There is no runtime control flow. Its structural role is compile-time indirection: consumers include this file to name AST types in pointers, references, virtual method signatures, and templates, and only include full definitions where object layout or inline method bodies require them.

## Dependencies
This file intentionally has no `#include` directives. It relies only on namespace structure and repeated manual synchronization with the real AST declarations in the other headers.

## Integration points
`rust-ast-visitor.h` includes this file directly, which is a strong example of its purpose: the visitor interface needs to name many AST classes in method signatures without forcing every includer to parse all AST definitions. Any other header that defines interfaces over AST types can use this file in the same way.

## Risks
Manual forward-declaration lists drift easily. Every new AST node or renamed type must be reflected here or downstream interface headers will fail to compile or will be forced to include heavier headers. Because the file mirrors the entire AST surface, it is a maintenance hotspot during AST schema evolution even though it has no behavior.

## Test/build signals
The strongest signal here is build breakage: if this file falls out of sync, dependent interface headers fail quickly. The grouping comments by source header are also a maintainability aid, making it easier to update declarations when AST families change.
