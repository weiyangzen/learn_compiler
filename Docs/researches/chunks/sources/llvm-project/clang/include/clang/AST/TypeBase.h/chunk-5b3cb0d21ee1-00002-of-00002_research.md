## `sources/llvm-project/clang/include/clang/AST/TypeBase.h`

This chunk defines late `clang::Type` subclasses and many inline `QualType` / `Type` classification helpers. It is core AST type-system infrastructure: template specializations, dependent names, pack expansions, Objective-C object types, atomic/OpenCL pipe/BitInt/predefined-sugar types, qualifier handling, type-source metadata, diagnostics streaming, and `Type::getAs`/`castAs` sugar-stripping behavior.

Important symbols:
- `DeducedTemplateSpecializationType`: stores a `TemplateName` for CTAD-like deduced template specialization; profiles by deduced kind/type, keyword, and template.
- `TemplateSpecializationType`: represents class/alias/template-template specializations with trailing `TemplateArgument` storage; tracks alias-template substitutions via `isTypeAlias()`, exposes `getAliasedType()`, `template_arguments()`, `desugar()`, and dependence checks.
- `DependentNameType`: dependent qualified type names such as `typename T::type`; profiles keyword, nested-name-specifier, and identifier.
- `PackExpansionType`: C++ variadic pack expansion type with pattern and optional expansion count.
- `ObjCProtocolQualifiers<T>`: CRTP helper for protocol qualifier storage/iteration.
- `ObjCTypeParamType`, `ObjCObjectType`, `ObjCObjectTypeImpl`, `ObjCInterfaceType`, `ObjCObjectPointerType`: Objective-C generic/object/interface/pointer type model, with trailing storage for type arguments and protocol lists.
- `AtomicType`, `PipeType`, `BitIntType`, `DependentBitIntType`, `PredefinedSugarType`: language-extension or builtin-related type nodes.
- `QualifierCollector`: strips and reapplies qualifiers across `QualType`.
- `TypeSourceInfo`: owns a `QualType` plus trailing `TypeLoc` data allocated by `ASTContext`.
- Inline helpers: `QualType::split`, canonical/qualification queries, `Type::is*` predicates, diagnostic `operator<<`, and template `Type::getAs`, `getAsAdjusted`, `castAs`.

Dependencies visible in this chunk include LLVM support types (`FoldingSetNode`, `FoldingSetNodeID`, `PointerIntPair`, `ArrayRef`, `iterator_range`, `APSInt`), Clang AST types (`ASTContext`, `QualType`, `TemplateName`, `TemplateArgument`, `NestedNameSpecifier`, `ObjC*Decl`, `Expr`, `TypeLoc`, `FunctionProtoType`), diagnostics (`StreamingDiagnostic`, `DiagnosticsEngine`), and generated `.def` files for OpenCL image/extension and HLSL intangible builtin type predicates.

Integration role:
- These classes are mostly constructed by `ASTContext`, often with private constructors and trailing allocation layouts.
- `Profile` methods integrate with LLVM folding sets for uniquing/canonicalization.
- `desugar()`, `isSugared()`, canonical-type checks, and `getAs`/`castAs` are central to semantic analysis code that needs to preserve or ignore type sugar deliberately.
- Objective-C types bridge source spelling, protocol qualifiers, generics, `id`/`Class`, `__kindof`, and superclass substitution.
- OpenCL/HLSL predicates expose target/language-specific builtin categories to Sema and diagnostics.

Risks and invariants:
- Several classes depend on exact trailing-object memory layout via `reinterpret_cast`; field additions can silently break storage offsets, as noted for `ObjCObjectTypeImpl`.
- Bitfield limits matter: Objective-C protocol counts and `BitIntType::NumBits : 24` have bounded storage.
- `TemplateSpecializationType::anyDependentTemplateArguments` warns callers to use converted arguments, not merely specified arguments.
- `getAs<T>` intentionally rejects array types via `static_assert`; callers must use `getAsArrayTypeUnsafe`.
- `getAsAdjusted<T>` strips only selected sugar/adjustment wrappers and may still return `nullptr` even if canonical type matches.
- Objective-C protocol qualifier behavior currently discards earlier qualifiers in some sugar chains, documented in `ObjCObjectPointerType::getObjectType()` comments.
- Canonical-vs-local qualifier handling is subtle: many `QualType` predicates combine local fast qualifiers with canonical local qualifiers.

Study notes:
- Read this as the public inline surface of Clang’s type system: many semantic checks elsewhere likely call these predicates rather than inspecting subclasses directly.
- Pay close attention to “sugar” versus canonical type. A type can be source-preserving sugar while semantic queries usually route through `CanonicalType`.
- `Profile` implementations define identity for uniqued AST nodes; changes there affect ASTContext caching behavior.
- Objective-C support is heavily storage-sensitive and has separate “as written” versus semantic queries for type arguments and `__kindof`.
- Generated predicate blocks from `.def` files are extension points for OpenCL/HLSL builtin type families.
