# Research: sources/gcc/gcc/m2/gm2-compiler/SymbolKey.def

## Purpose
`SymbolKey.def` provides binary-tree storage for name-to-symbol mappings. The comments say it is used by `SymbolTable` to implement scoping, making it a low-level indexing primitive for symbol lookup rather than the high-level symbol database itself.

## Important APIs/Data Structures
- Constants and opaque type: `NulKey`, `SymbolTree`.
- Callback types: `IsSymbol`, `PerformOperation`.
- Lifecycle: `InitTree`, `KillTree`.
- Core map operations: `GetSymKey`, `PutSymKey`, `DelSymKey`, `ContainsSymKey`.
- Query/traversal: `IsEmptyTree`, `DoesTreeContainAny`, `ForeachNodeDo`, `NoOfNodes`, `ForeachNodeConditionDo`.
- Key/value model: `NameKey.Name` maps to `SYSTEM.WORD` symbol keys.

## Control Flow
The interface implies a standard tree-backed map flow:
1. Create a tree with `InitTree`.
2. Insert or delete scoped symbol bindings.
3. Query by name during semantic lookup.
4. Traverse nodes in-order for reporting, filtering, or scope sweeps.
5. Destroy the tree when the owning scope or symbol structure is released.

## Dependencies
- `NameKey.Name` is the lookup key domain.
- `SYSTEM.WORD` is the stored symbol ID type.
- The comments explicitly identify `SymbolTable` as a primary consumer.

## Integration Points
- Foundational component for per-scope name lookup in the compiler.
- Conditional traversal APIs support higher-level checks such as “does this scope contain any symbols matching predicate X”.

## Risks
- Tree shape and balancing policy are hidden; if unbalanced, large scopes could degrade lookup performance.
- In-order traversal semantics can leak into callers that accidentally depend on ordering.
- `WORD`-typed values are generic enough that misuse outside symbol IDs is possible.

## Test/Build Signals
- The contract is well specified in comments and is suitable for focused unit tests around insertion, deletion, containment, and conditional traversal.
- Since `SymbolTable` depends on it for scoping, integration failures would show up as shadowing or lookup regressions.
