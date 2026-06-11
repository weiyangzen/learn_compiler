## `sources/llvm-project/clang/lib/AST/Type.cpp`
Purpose: core implementation of Clang’s semantic type system. This file defines qualifier logic, type classification/predicates, desugaring/canonicalization, uniquing profiles for arena-allocated type nodes, Objective-C/C++/target-specific type transformations, and cached linkage / visibility properties used across semantic analysis and ABI-sensitive codegen.

Important symbols/configuration:
- `Qualifiers` and `QualType` helpers: qualifier superset checks, constant-storage checks, postfix declarator detection, desugaring, Objective-C substitution, ARC/lifetime queries, POD/trivial/layout/literal predicates.
- Type-node constructors / `Profile(...)` methods for arrays, vectors, matrices, bit-int, typedef/using, attributed types, template specializations, pack indexing, function proto types, Objective-C object types, HLSL resource wrappers, overflow-behavior wrappers. These drive `ASTContext` uniquing via `llvm::FoldingSet`.
- `SimpleTransformVisitor`, `SubstObjCTypeArgsVisitor`, `StripObjCKindOfTypeVisitor`: recursive rebuild visitors that preserve qualifiers while rewriting nested types.
- `FunctionProtoType` stores ABI-relevant details: calling convention, qualifiers, exception spec, SME attributes, parameter attributes, trailing return, CFI salt/unchecked-callee, and `FunctionEffects`.
- Target / language switches appear throughout: `LangOpts`, `TargetInfo`, `TargetCXXABI`, OpenCL/SYCL/CUDA/HLSL/WebAssembly/SVE/RVV/HLSL builtin handling, MS ABI member-pointer incompleteness rule.

Dependencies:
- Heavy coupling to `ASTContext`, declaration nodes (`Decl*`, `CXXRecordDecl`, Objective-C decls, templates), expressions for dependent sizes/noexcept/effects, and Clang basic enums (`LangAS`, exception-spec kinds, calling convs, elaborated keywords).
- Uses generated macro tables from `TypeNodes.inc`, builtin-type defs, vector-type defs, and attribute enums to keep behavior synchronized with type-class inventories.

Integration role:
- This is the semantic backbone underneath parsing, Sema, template instantiation, diagnostic printing, ABI classification, and codegen queries. Many “is X type?” decisions here directly control language-rule enforcement and target lowering behavior.
- The linkage cache (`TypePropertyCache`, `computeCachedProperties`, `LinkageComputer`) feeds visibility / ODR-sensitive logic without recomputing full type graphs.

Risks:
- Very high regression surface: small changes alter canonicalization, dependence bits, or qualifier propagation and can silently break template behavior, overload resolution, mangling, ARC, or target address-space legality.
- Visitor-based transforms must preserve sugar vs canonical form carefully; returning rebuilt types unnecessarily can perturb pointer identity and uniquing assumptions.
- Function type packing is dense and ABI-sensitive; mismatched trailing-object layout or missing dependence propagation would be hard to diagnose.
- Target-specific branches are numerous; adding new address spaces / builtins / calling conventions requires updating many predicates to avoid inconsistent behavior.

Study notes:
- Read this as clusters: qualifier rules, type construction/profiling, sugar/desugaring, Objective-C substitution, scalar/type-trait predicates, linkage caching, then specialized extensions (`OverflowBehaviorType`, `FunctionEffect`, HLSL).
- The recurring pattern is: canonical type + dependence bits + trailing-object storage + `Profile` for uniquing.
- The `TypeNodes.inc` macro dispatches are the main extensibility point; adding a new `Type` subclass usually requires touching many switch/visitor sites in this file.

## `sources/llvm-project/clang/lib/AST/TypeLoc.cpp`
Purpose: implementation of `TypeLoc`, Clang’s source-location wrapper for semantic `Type` trees. It manages per-node source-data sizing/alignment, traversal to child `TypeLoc`s, initialization of trivial source info, copying, and source-range queries for diagnostics/refactoring.

Important symbols/configuration:
- Visitor utilities: `TypeLocRanger`, `TypeAligner`, `TypeSizer`, `NextLoc`, `TypeLocCopier`, `TSTChecker`, `GetContainedAutoTypeLocVisitor`.
- `TypeLoc::getFullDataSizeForType`, `getLocalAlignmentForType`, `getNextTypeLocImpl`, `initializeImpl`, `copy`: these define the packed memory layout of `TypeSourceInfo`.
- Range logic in `getBeginLoc`, `getEndLoc`, `getNonElaboratedBeginLoc`, `findNullabilityLoc`, `findExplicitQualifierLoc`, `getPrefix`, `IgnoreParensImpl`; these are syntax-sensitive and distinguish prefix vs suffix declarator forms.
- Specialized initializers for `ObjC*TypeLoc`, `TemplateSpecializationTypeLoc`, `AutoTypeLoc`, `DeducedTemplateSpecializationTypeLoc`, `TypeOfTypeLoc`, `UnaryTransformTypeLoc`, plus trivial concept-reference construction for constrained `auto`.
- `BuiltinTypeLoc::getWrittenTypeSpec` maps semantic builtin kinds back to parsed type-specifier tokens, using extra local data when the written spelling is ambiguous.

Dependencies:
- Depends on `TypeLoc` subclasses, `ASTContext` trivial `TypeSourceInfo` creation, template argument location infrastructure, `NestedNameSpecifierLocBuilder`, concepts (`ConceptReference`), source ranges/locations, and attribute objects for nullability and other annotated types.
- Generated `TypeLocNodes.def` drives most exhaustive per-subclass visitor dispatch.

Integration role:
- Bridges parser-produced spelling info and AST semantic types. Diagnostics, fix-its, refactoring, pretty-printing, and any tool needing exact written syntax rely on these location trees rather than raw `Type`.
- The layout/alignment code is effectively binary-tooling relevant inside Clang’s AST arena: `TypeSourceInfo` consumers assume packed per-node data is computed identically here and in allocation sites.

Risks:
- Memory-layout code is fragile: incorrect alignment/size logic or `copy()` assumptions can corrupt adjacent `TypeLoc` payloads.
- Source-range computation is syntax-form dependent; mistakes here yield misleading diagnostics for trailing returns, array/function declarators, elaborated names, or ObjC pointer sugar.
- Trivial initialization intentionally reuses one `SourceLocation`; downstream code must not mistake these synthesized `TypeLoc`s for precise parser output.

Study notes:
- Start with the generic infrastructure (`getFullDataSizeForType`, `initializeImpl`, `copy`) before the per-type initializers.
- `TypeLoc` traversal mirrors `Type` structure but tracks written syntax, so “next” means inner declarator/type component, not arbitrary AST child order.
- The file’s main invariants are: each `TypeLoc` knows its local payload size/alignment, can expose the next inner `TypeLoc`, and can reconstruct enough spelling info for diagnostics even from trivial source info.
