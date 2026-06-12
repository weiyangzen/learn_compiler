# Research: sources/gcc/gcc/d/dmd/expression.h

## Purpose
This header defines the DMD AST hierarchy for expressions. It covers literals, symbol references, calls, allocations, indexing/slicing, unary/binary operators, assignment forms, default-initializer markers, and a large set of semantic/CTFE helper entry points.

## Important APIs/data structures
- Namespace helpers:
  - `expressionSemantic`
  - `defaultInit`
  - `ctfeInterpret`
  - `expandTuples`
  - `optimize`
  - `isIdentical`, `equals`, `isLvalue`, `canElideCopy`
  - conversion helpers `toBool`, `toInteger`, `toReal`, `toComplex`, `toStringExp`
- `Expression`: base node with `type`, `loc`, `op`, flags, syntax-copy hooks, and a large family of `isX()` classifiers.
- Literal/data nodes: `IntegerExp`, `RealExp`, `ComplexExp`, `StringExp`, `StructLiteralExp`, `ArrayLiteralExp`, `AssocArrayLiteralExp`, `NullExp`, `ErrorExp`.
- Symbol/reference nodes: `IdentifierExp`, `DsymbolExp`, `ThisExp`, `VarExp`, `SymOffExp`, `OverExp`, `DeclarationExp`, `TypeExp`, `ScopeExp`, `TemplateExp`.
- Call/allocation nodes: `CallExp`, `NewExp`, `NewAnonClassExp`, `DelegateExp`, `FuncExp`.
- Structural operator families: `UnaExp`, `BinExp`, `BinAssignExp`, then all concrete operator nodes.
- Lowering/caching fields such as `lowering`, `loweredFrom`, `ownedByCtfe`, and bounds-analysis flags.

## Control flow
The file is declarative, but it encodes the core expression dataflow of the compiler. Expressions start as parsed AST with opcode and operands, semantic analysis resolves types/symbols and may populate lowering caches, CTFE can reinterpret or own values (`OWNEDctfe`/`OWNEDcache`), and later codegen walks the same hierarchy using opcode-specific subclasses and helper predicates.

## Dependencies
- `ast_node.h`, `globals.h`, `arraytypes.h`, `visitor.h`, `tokens.h`
- Root numeric/optional helpers from `root/complex_t.h`, `dcompat.h`, and `optional.h`
- Forward declarations for types, symbols, declarations, templates, and aggregates.

## Integration points
- `decl.cc` and other GCC-side lowering code consume expression nodes for initializers, function bodies, bounds checks, class literals, and call lowering.
- CTFE support in `ctfe.h` extends this hierarchy with interpreter-specific nodes.
- Semantic and optimization phases depend on the helper entry points declared here.

## Risks
- This is one of the largest AST surfaces in the compiler; many nodes carry phase-specific caches (`lowering`, bounds flags, ownership markers) that must remain coherent across semantic analysis, optimization, CTFE, and codegen.
- The extensive `isX()` interface and opcode enum pairing mean implementation drift can silently misclassify nodes.
- Structural literals and lowered forms are especially sensitive because they can cross from compile-time evaluation into emitted static data.

## Test/build signals
- Expression-heavy parsing, semantic, CTFE, and codegen tests are all relevant: literals, calls, slicing, operators, UFCS rewrites, lowerings, and class/struct literals.
- Regressions appear as wrong constant folding, bad lowering, incorrect lvalue handling, or downstream codegen/internal-compiler failures.
