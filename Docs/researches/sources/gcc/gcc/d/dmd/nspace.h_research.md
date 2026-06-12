# Research: sources/gcc/gcc/d/dmd/nspace.h

## Purpose
Defines the AST node representing a C++ namespace scope in D source, carrying the expression form of the namespace name and the `ScopeDsymbol` behavior needed for nested lookup.

## Important APIs/data structures
`Nspace` derives from `ScopeDsymbol`, stores `Expression *identExp`, and exposes `syntaxCopy`, `kind`, and `accept`.

## Control flow
The node is created from parsed `extern(C++, namespace)` constructs, cloned via `syntaxCopy` when templates/mixins duplicate syntax, and later visited by semantic/codegen infrastructure as a scoped symbol owner.

## Dependencies
Depends on `dsymbol.h`, which provides `ScopeDsymbol`, `Expression`, and visitor hooks transitively.

## Integration points
`visitor.h` lists `Nspace` as a `ScopeDsymbol` specialization. `scope.h` also carries a `CPPNamespaceDeclaration *namespace_` field, so namespace state flows into semantic context and later C++ interop/mangling decisions.

## Risks
The header is small but namespace handling is ABI-sensitive. If `identExp` and semantic namespace state diverge, symbol lookup and mangling will disagree.

## Test/build signals
Signals include correct parsing/cloning of namespace declarations and consistent C++ symbol qualification through semantic and codegen phases.
