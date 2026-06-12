# Research: sources/gcc/gcc/d/dmd/declaration.h

## Purpose
This header defines the DMD AST hierarchy for declarations: generic declarations, variables, functions, special member functions, aliases, tuples, and all `TypeInfo` declaration variants. It also publishes storage-class flags and key semantic helper APIs.

## Important APIs/data structures
- Storage class bitmask constants `STC*`, plus grouped masks `STC_TYPECTOR` and `STC_FUNCATTR`.
- `Declaration`: base for typed/named declarations with linkage, visibility, storage class, and mangle override state.
- `VarDeclaration` and `BitFieldDeclaration`: variable storage, initialization, destruction, layout, CTFE stack info, and flag accessors.
- `FuncDeclaration`: large function node carrying body, overload links, local symbol tables, hidden/result vars, closure metadata, semantic status bits, inline/builtin/ABI flags, and Objective-C integration.
- Specialized declarations: `TupleDeclaration`, `AliasDeclaration`, `OverDeclaration`, `FuncAliasDeclaration`, `FuncLiteralDeclaration`, constructors/destructors, static ctor/dtor, invariant, unittest, `NewDeclaration`, and the `TypeInfo*Declaration` family.
- Semantic helpers in namespace `dmd`: `functionSemantic`, `functionSemantic3`, `needsClosure`, `leastAsSpecialized`, `isVirtual`, `genCfunc`, `isAbstract`, and more.

## Control flow
The file is declarative, but it defines the state machines semantic and codegen layers rely on. Storage classes and many bool accessors encode semantic conclusions, while `FuncDeclaration` in particular accumulates parsing, contract, closure, inference, and ABI state across semantic passes before codegen consumes it.

## Dependencies
- `dsymbol.h`, `mtype.h`, `objc.h`, `tokens.h`
- Forward references to expressions, statements, initializers, labels, and helper structs.

## Integration points
- `decl.cc` is the direct GCC-side consumer for nearly every declaration class in this header.
- Semantic passes use the helper APIs and mutable flag fields to drive overload resolution, closure analysis, inlining, contracts, and attribute inference.
- RTTI/TypeInfo generation and aggregate codegen depend on the `TypeInfo*Declaration` subclasses.

## Risks
- `FuncDeclaration` is extremely stateful and easy to misuse; many flags cache semantic decisions that must remain consistent with the function body and type.
- Storage class bitmasks are pervasive ABI/semantic inputs, so bit reuse or misinterpretation would have wide fallout.
- `VarDeclaration` mixes semantic, codegen, and CTFE state, raising the chance of phase-order bugs.

## Test/build signals
- Broad declaration-heavy coverage is required: overloads, closures, contracts, constructors/destructors, RTTI, special linkage, and storage-class semantics.
- Regressions can appear as semantic misclassification, wrong mangling/linkage, closure bugs, or incorrect variable lifetime handling.
