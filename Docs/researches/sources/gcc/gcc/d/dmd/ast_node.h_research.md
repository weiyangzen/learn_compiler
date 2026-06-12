# Research: sources/gcc/gcc/d/dmd/ast_node.h

## Purpose
This header defines the minimal abstract base for DMD AST nodes that participate in the visitor hierarchy.

## Important APIs/data structures
- `class ASTNode : public RootObject`
- Pure virtual `accept(Visitor*)`

## Control flow
There is no runtime control flow beyond polymorphic dispatch. Every AST subclass implements `accept` so visitor-based semantic, documentation, or codegen traversals can operate without pervasive casts.

## Dependencies
- `rootobject.h`
- Forward declaration of `Visitor`

## Integration points
- `Dsymbol`, `Expression`, and `Condition` all derive from `ASTNode`.
- Any visitor-based traversal in the front end depends on this base contract.

## Risks
- This class is intentionally tiny; the main risk is architectural. If a node forgets to implement `accept` correctly, whole visitor pipelines silently miss it.

## Test/build signals
- Build success of AST headers and visitor users is the direct signal.
- Behavioral signals come from traversals reaching all expected node kinds.
