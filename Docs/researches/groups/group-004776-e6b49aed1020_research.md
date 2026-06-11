## `sources/llvm-project/clang/include/clang/AST/TypeLoc.h`
Purpose: defines `clang::TypeLoc`, the source-location sidecar for `QualType`, plus the full family of concrete `*TypeLoc` wrappers used to preserve spelling/source structure of types independently from canonical `Type` nodes.

Important symbols/configuration:
- `TypeLoc` stores `Ty` as an opaque `QualType` pointer and `Data` as an untyped tail-allocated blob; `getTypeLocClass()` mirrors `Type::TypeClass` plus `Qualified`.
- `UnqualTypeLoc` and `QualifiedTypeLoc` split qualified vs unqualified storage; `QualifiedTypeLoc` intentionally stores no direct qualifier locations.
- `ConcreteTypeLoc` and `InheritingConcreteTypeLoc` are the metaprogramming backbone. They compute local-data size/alignment, inner-type layout, and pointer arithmetic for tail storage.
- Concrete loc classes encode spelling for most type forms: `BuiltinTypeLoc`, `TagTypeLoc`, `FunctionTypeLoc`, `TemplateSpecializationTypeLoc`, `AutoTypeLoc`, `ObjCObjectTypeLoc`, `AtomicTypeLoc`, etc.
- `TypeLoc::getAsAdjusted()` peels syntactic wrappers such as parens, attributes, macro qualification, and adjusted types.

Dependencies/integration:
- Depends on `TypeBase.h`, `TemplateBase.h`, `NestedNameSpecifierBase.h`, `Specifiers.h`, `SourceLocation.h`, and LLVM alignment/casting helpers.
- Integrates with `TypeSourceInfo` via tail-allocated storage immediately after the `TypeSourceInfo` object.
- Macro-generated type families depend on `TypeLocNodes.def` and `TypeNodes.inc`.

Risks:
- Heavy reliance on raw `void *` storage, `memcpy`, `memset`, `reinterpret_cast`, and alignment math makes this ABI/layout-sensitive.
- Many `copy` paths assume the exact same full-data size and type identity.
- Several comments note intentionally missing source fidelity or incomplete implementations (`FIXME` for vectors, qualifiers, decltype parens, etc.), so tooling must not assume complete spelling reconstruction.

Study notes:
- Read this as a memory-layout framework first, then as a catalog of concrete loc records.
- Track the “inner type” contract: many locs are wrappers whose next `TypeLoc` lives immediately after their local tail data.

## `sources/llvm-project/clang/include/clang/AST/TypeLocNodes.def`
Purpose: X-macro registry for all `TypeLoc` node classes.

Important symbols/configuration:
- Defines expansion hooks `TYPELOC`, `UNQUAL_TYPELOC`, and `ABSTRACT_TYPELOC`.
- Inserts `TYPELOC(Qualified, TypeLoc)` manually, then maps `TypeNodes.inc` type classes into `...Loc` names.

Dependencies/integration:
- Included by `TypeLoc.h` for forward declarations and by `TypeLocVisitor.h` for switch generation.
- Tied directly to `clang/AST/TypeNodes.inc`; the two files must stay structurally consistent.

Risks:
- Any mismatch between `Type` node taxonomy and `TypeLoc` taxonomy breaks generated switches and casts.
- Because this is macro-driven, errors often surface far from the source edit site.

Study notes:
- This file is metadata, not implementation; its main value is understanding how Clang keeps `Type` and `TypeLoc` families synchronized.

## `sources/llvm-project/clang/include/clang/AST/TypeLocVisitor.h`
Purpose: CRTP visitor for `TypeLoc` subclasses.

Important symbols/configuration:
- `TypeLocVisitor<ImplClass, RetTy>` exposes `Visit(TypeLoc)` and `Visit(UnqualTypeLoc)`.
- Dispatch is generated from `TypeLocNodes.def`; per-node fallback methods call the parent visitor method, ultimately bottoming out at `VisitTypeLoc`.

Dependencies/integration:
- Depends on `TypeLoc.h` and `llvm_unreachable`.
- Used by clients that need source-spelling-aware traversal rather than pure `Type` traversal.

Risks:
- `Visit(UnqualTypeLoc)` must never see `QualifiedTypeLoc`; callers need to respect that separation.
- Switch coverage depends entirely on `TypeLocNodes.def` staying current.

Study notes:
- This is parallel to `TypeVisitor.h` but dispatches on source-info wrappers, not semantic type nodes.

## `sources/llvm-project/clang/include/clang/AST/TypeOrdering.h`
Purpose: provides total ordering and dense-map traits for `QualType` and `CanQualType`.

Important symbols/configuration:
- `QualTypeOrdering` orders by `getAsOpaquePtr()` using `std::less<void*>`.
- `llvm::DenseMapInfo<clang::QualType>` and `DenseMapInfo<clang::CanQualType>` define empty/tombstone keys, hashing, and equality via opaque pointers.

Dependencies/integration:
- Depends on `CanonicalType.h` and `Type.h`.
- Enables `QualType` use in ordered containers and LLVM dense hash containers without custom wrapper code.

Risks:
- Ordering/hashing are pointer-identity based, not structural; semantics depend on ASTContext type uniquing.
- Tombstone keys use `reinterpret_cast<clang::Type *>(-1)`, so this is tightly coupled to LLVM dense-map conventions.

Study notes:
- This file is infrastructure for maps/sets, not semantic type comparison logic.

## `sources/llvm-project/clang/include/clang/AST/TypeProperties.td`
Purpose: TableGen schema describing serializable/reconstructible properties of many `Type` subclasses and how to recreate them from an `ASTContext`.

Important symbols/configuration:
- Each `let Class = ... in { ... }` block declares `Property`, optional `Override`, and `Creator`.
- Properties cover semantic payload only: element/pointee types, qualifiers, template args, function ext-info, Objective-C qualifiers, HLSL attrs, etc.
- `Creator` snippets call `ASTContext` factories such as `getPointerType`, `getFunctionType`, `getTemplateSpecializationType`, `getAutoType`.

Dependencies/integration:
- Includes `PropertiesBase.td` and `TypeNodes.td`.
- Feeds TableGen-based AST serialization/reflection/codegen machinery elsewhere in Clang.
- Mirrors many classes from `Type.h`, not `TypeLoc.h`.

Risks:
- Property sets must stay consistent with type invariants and AST factory expectations; missing/extra fields can silently corrupt serialization or import/export behavior.
- Several classes use `Override` with ignored properties, which is subtle but important for canonical/cached types like `DecayedType`, `ExtVectorType`, or `ObjCInterfaceType`.

Study notes:
- This file is best read as “what data defines a type node for persistence/reconstruction”.
- Pay attention to conditionals such as canonical-vs-noncanonical tag/using types and optional/template-dependent fields.

## `sources/llvm-project/clang/include/clang/AST/TypeVisitor.h`
Purpose: CRTP visitor for semantic `Type` subclasses.

Important symbols/configuration:
- `TypeVisitor<ImplClass, RetTy>::Visit(const Type *)` switches on `Type::TypeClass`.
- Generated per-type methods fall back to the parent class handler via `TypeNodes.inc`, ending at `VisitType(const Type*)`.

Dependencies/integration:
- Depends only on `Type.h`.
- Core utility for AST analyses that care about semantic type hierarchy, without source-location detail.

Risks:
- Requires non-null, valid `Type*`; unmatched enum cases end in `llvm_unreachable`.
- Like `TypeLocVisitor`, coverage depends on keeping `TypeNodes.inc` synchronized with the hierarchy.

Study notes:
- Compare with `TypeLocVisitor.h`: same dispatch pattern, different abstraction layer.

## `sources/llvm-project/clang/include/clang/AST/UnresolvedSet.h`
Purpose: small container abstraction for sets of unresolved declarations, storing `DeclAccessPair` entries used during name lookup / overload-resolution-related AST nodes.

Important symbols/configuration:
- `UnresolvedSetIterator` is a random-access iterator adaptor exposing `getDecl`, `getAccess`, `getPair`, and mutation helpers.
- `UnresolvedSetImpl` provides common operations: `addDecl`, `replace`, `erase`, `truncate`, `append`, `assign`, indexing, and iteration.
- `UnresolvedSet<InlineCapacity>` is a thin subclass with inline `SmallVector` storage.

Dependencies/integration:
- Depends on `DeclAccessPair`, `AccessSpecifier`, `ArrayRef`, `SmallVector`, and LLVM iterator utilities.
- Used by AST nodes such as overload/unresolved lookup expressions; friend declarations mention `OverloadExpr`.

Risks:
- `erase` is swap-with-last, so it does not preserve order.
- `UnresolvedSetImpl` reinterprets `this` as `SmallVectorImpl<DeclAccessPair>`; this layout trick relies on `UnresolvedSet` being the only subclass and having `Decls` as the first/compatible storage target.
- Iterator mutation APIs expose internal storage directly.

Study notes:
- This is a storage façade optimized for AST internals, not a general-purpose stable set abstraction.

## `sources/llvm-project/clang/include/clang/AST/VTTBuilder.h`
Purpose: declares the builder for VTT layouts used by C++ ABI support for construction/destruction of classes with virtual bases.

Important symbols/configuration:
- `VTTVTable` identifies a base subobject and whether it is virtual.
- `VTTComponent` stores a VTT entry as `(VTableIndex, BaseSubobject)`.
- `VTTBuilder` accumulates `VTTVTables`, `VTTComponents`, `SubVTTIndices`, and `SecondaryVirtualPointerIndices`.
- Internal layout helpers include `LayoutVTT`, `LayoutSecondaryVTTs`, `LayoutSecondaryVirtualPointers`, and `LayoutVirtualVTTs`.

Dependencies/integration:
- Depends on `BaseSubobject`, `CharUnits`, `ASTRecordLayout`, `CXXRecordDecl`, and LLVM dense/small containers.
- This is ABI-lowering infrastructure consumed by later codegen/vtable-emission logic.

Risks:
- Correctness depends on subtle ABI rules around morally virtual bases, secondary VTTs, and construction order.
- Dense maps keyed by `BaseSubobject` imply stable structural identity and correct hashing/equality elsewhere.

Study notes:
- This header is declarative; the real algorithm lives in the implementation file.
- Understand it together with `VTableBuilder.h`, since VTTs are auxiliary structures around construction vtables.

## `sources/llvm-project/clang/include/clang/AST/VTableBuilder.h`
Purpose: declares the full vtable layout model and ABI-specific vtable computation contexts for Itanium and Microsoft ABIs.

Important symbols/configuration:
- `VTableComponent` is the core tagged payload for vtable entries: vcall/vbase offsets, offset-to-top, RTTI, function pointers, destructor pointers, and unused function pointers.
- `VTableLayout` stores grouped vtable components, thunk records, and address-point maps.
- `VTableContextBase` owns thunk computation and declares `computeVTableRelatedInformation`.
- `ItaniumVTableContext` provides layout lookup, construction-vtable creation, method slot lookup, virtual-base offset lookup, and original-method tracking.
- `MicrosoftVTableContext` tracks `VFPtr` locations, `VFTable` layouts, vbtable indices, and method locations in Microsoft ABI form.
- `VPtrInfo`, `VirtualBaseInfo`, and `MethodVFTableLocation` model intermediate ABI facts.

Dependencies/integration:
- Depends on inheritance/layout headers, `GlobalDecl`, `Thunk.h`, `ABI.h`, and LLVM dense/small containers.
- Central integration point between semantic C++ class hierarchy analysis and backend-facing codegen for vtables/vbtables/thunks.

Risks:
- `VTableComponent` bit-packs offsets/pointers into a 64-bit payload and assumes 8-byte pointer alignment plus bounded offset size.
- ABI-specific behavior is split across two large context classes; subtle divergence is expected and easy to break.
- Many query methods force lazy computation, so cache invalidation and canonical-decl assumptions matter.

Study notes:
- Start with `VTableComponent`/`VTableLayout`, then read `ItaniumVTableContext` and `MicrosoftVTableContext` as separate policy engines.
- `GlobalDecl` handling for destructors is especially important for correct slot/thunk interpretation.

## `sources/llvm-project/clang/include/clang/AST/pch.h`
Purpose: precompiled-header aggregation point for the `clangAST` library.

Important symbols/configuration:
- Pure include list: `ASTContext`, declarations, expressions, statements, visitors, OpenMP nodes, `Type.h`, and LLVM PCH support.

Dependencies/integration:
- Intended to accelerate compilation by precompiling the dominant AST surface area.
- Pulls in both core AST nodes and visitor utilities.

Risks:
- Broad inclusion increases rebuild sensitivity and can mask unnecessary header dependencies in users.
- No include guard here because it is a PCH aggregation file, not a normal public API header.

Study notes:
- Treat as build infrastructure, not API design.

## `sources/llvm-project/clang/include/clang/ASTMatchers/ASTMatchFinder.h`
Purpose: public entry point for Clang AST matcher execution, connecting matcher expressions to callbacks over an AST or subtree.

Important symbols/configuration:
- `MatchFinder` owns matcher registrations grouped by node category in `MatchersByType`.
- `MatchResult` packages `BoundNodes`, `ASTContext`, and `SourceManager`.
- `MatchCallback` defines `run`, TU lifecycle hooks, profiling ID, and optional traversal-kind override.
- `MatchFinderOptions` controls per-check profiling plus header/module skipping.
- Overloads of `addMatcher` support declarations, types, statements, `NestedNameSpecifier`, `TypeLoc`, ctor initializers, template argument locs, and attrs.
- Helper free functions `match`, `matchDynamic`, and `selectFirst` support one-off matching in tools/tests.

Dependencies/integration:
- Depends on `ASTMatchers.h`, LLVM timer/string/small-set utilities, and `std::optional`.
- This is the bridge between matcher DSL construction and actual AST traversal/consumer creation.

Risks:
- `addDynamicMatcher` sacrifices compile-time type safety; invalid top-level matchers can be accepted only at runtime.
- Callback ownership is external; `MatchFinder` does not own `MatchCallback*`.
- Traversal order is part of the documented contract, so internal matcher scheduling changes are semantically relevant.

Study notes:
- Read `MatchersByType` to understand the execution buckets.
- The templated `match(...)` helpers are convenient adapters around a temporary `MatchFinder` plus `CollectMatchesCallback`.
