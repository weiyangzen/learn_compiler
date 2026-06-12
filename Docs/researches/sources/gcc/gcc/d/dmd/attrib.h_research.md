# Research: sources/gcc/gcc/d/dmd/attrib.h

## Purpose
This header defines AST nodes for attributed declaration wrappers: storage classes, visibility, alignment, pragmas, conditional members, mixins, and user-defined attributes.

## Important APIs/data structures
- `AttribDeclaration`: base wrapper containing `Dsymbols *decl`.
- Specialized wrappers:
  - `StorageClassDeclaration`
  - `DeprecatedDeclaration`
  - `LinkDeclaration`
  - `CPPMangleDeclaration`
  - `CPPNamespaceDeclaration`
  - `VisibilityDeclaration`
  - `AlignDeclaration`
  - `AnonDeclaration`
  - `PragmaDeclaration`
  - `ConditionalDeclaration`
  - `StaticIfDeclaration`
  - `StaticForeachDeclaration`
  - `ForwardingAttribDeclaration`
  - `MixinDeclaration`
  - `UserAttributeDeclaration`
- Helper `dmd::getAttributes(UserAttributeDeclaration *)`

## Control flow
These nodes wrap nested declarations and let semantic/codegen passes decide whether, when, and under what modifiers the enclosed members should be visited. Conditional and static-foreach variants also carry cached scope state and expansion products, making them deferred-control nodes rather than simple annotations.

## Dependencies
- Depends on `dsymbol.h` and `root/port.h`.
- References `Condition`, `StaticForeach`, and `Expression`.

## Integration points
- `decl.cc`'s `DeclVisitor` explicitly unwraps `AttribDeclaration`, warns on selected pragmas, and toggles unit-test context through `ConditionalDeclaration`.
- Semantic passes consume visibility, linkage, alignment, and mixin content from these nodes before lower layers see the enclosed declarations.

## Risks
- Attribute wrappers alter traversal semantics as well as metadata; treating them as passive annotations would miss conditional inclusion or mixin expansion.
- Cached expansion/scope fields in static-if and static-foreach nodes can go stale across repeated semantic phases.

## Test/build signals
- Signals come from correct attribute-sensitive semantic/codegen behavior: visibility, linkage, mixins, conditional members, and pragma diagnostics.
- Regressions show up as missing members, wrongly emitted declarations, or incorrect attribute propagation.
