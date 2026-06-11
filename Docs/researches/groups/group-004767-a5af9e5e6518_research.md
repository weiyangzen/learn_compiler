## `sources/llvm-project/clang/include/clang/AST/DeclCXX.h`
Primary C++ AST declaration header for Clang. It defines most non-template, non-friend C++ `Decl` subclasses plus supporting value types used to model class structure, special members, lambdas, using-declarations, linkage specs, decomposition bindings, MS extensions, and AST-only synthetic declarations.

Important symbols:
- `AccessSpecDecl`, `CXXBaseSpecifier`: syntax/semantic wrappers for member access sections and base-class entries. `CXXBaseSpecifier` stores normalized semantic access while preserving source-written access and pack-expansion state.
- `CXXRecordDecl`: central class-model node. Its `DefinitionData` bitfields cache semantic properties such as triviality, aggregate-ness, standard-layout, polymorphism, abstractness, inherited constructors, constexpr/trivial special members, visible conversions, bases / vbases, ODR hash, and friend list. `LambdaDefinitionData` extends this with capture/default-capture/template/mangling metadata.
- Special-member logic is heavily encoded in small predicates such as `needsImplicit*`, `needsOverloadResolutionFor*`, `defaulted*IsDeleted`, `hasSimple*`, `hasTrivial*`, `hasNonTrivial*`, and literal / structural / trivially-copyable queries. These are core semantic cache APIs for Sema, overload resolution, CodeGen, ABI, and diagnostics.
- Lambda support is deep: call operator lookup, static invoker, captures, mangling numbering, context declaration, dependency kind, generic-lambda template parameter access, capture-field mapping.
- Class hierarchy APIs: `setBases`, `lookupInBases`, `isDerivedFrom`, `isVirtuallyDerivedFrom`, `forallBases`, `getFinalOverriders`, `getIndirectPrimaryBases`, `MergeAccess`.
- Function/member declarations: `ExplicitSpecifier`, `CXXDeductionGuideDecl`, `RequiresExprBodyDecl`, `CXXMethodDecl`, `CXXConstructorDecl`, `CXXDestructorDecl`, `CXXConversionDecl`, `CXXCtorInitializer`.
- Name-import machinery: `UsingDirectiveDecl`, `NamespaceAliasDecl`, `UsingShadowDecl`, `BaseUsingDecl`, `UsingDecl`, `ConstructorUsingShadowDecl`, `UsingEnumDecl`, `UsingPackDecl`, `UnresolvedUsingValueDecl`, `UnresolvedUsingTypenameDecl`, `UnresolvedUsingIfExistsDecl`.
- Other notable AST-only declarations: `StaticAssertDecl`, `BindingDecl`, `DecompositionDecl`, `MSPropertyDecl`, `MSGuidDecl`, `UnnamedGlobalConstantDecl`, `LifetimeExtendedTemporaryDecl`.

Dependencies and integration:
- Builds on `Decl.h`, `DeclBase.h`, `Redeclarable.h`, `Expr.h`, `Stmt.h`, `TypeBase.h`, `TypeLoc.h`, `ExternalASTSource.h`, plus many LLVM ADTs (`PointerUnion`, `PointerIntPair`, `TinyPtrVector`, `TrailingObjects`).
- `CXXRecordDecl` friends `ASTDeclReader/Writer`, `ASTReader/Writer`, importer/merger classes: this header is tightly coupled to AST serialization and cross-AST merging.
- Several APIs assume Sema has populated invariants; asserts explicitly guard that computed flags are queried only after semantic completion.

Risks / sharp edges:
- `DefinitionData` and nested bitfields are ABI- and memory-layout-sensitive; many comments mention Microsoft ABI workarounds and serialization implications.
- Many predicates are cached-state views, not recomputation. Calling them before class completion or before Sema populates overload-resolution outcomes can trip assertions or yield incomplete answers.
- Friend lists are stored in reverse order; lookup structures and lazy pointers may deserialize on demand, so traversal order and mutation timing matter.
- Constructor trailing-object allocation (`InheritedConstructor`, `ExplicitSpecifier`) makes allocation-kind mismatches dangerous.
- Lambda numbering / context rules encode ABI-sensitive Itanium and MS behavior; modifications here can silently break mangling compatibility.

Study notes:
- Treat `CXXRecordDecl` as the semantic hub for “what Clang knows about a class”.
- Separate “as written” vs “semantic normalized” access/triviality/special-member concepts when reading code paths.
- For follow-up, pair this header with implementations of `completeDefinition`, base lookup, special-member synthesis, and AST serialization to see when cached flags become authoritative.

## `sources/llvm-project/clang/include/clang/AST/DeclContextInternals.h`
Internal storage layer for `DeclContext` name lookup tables. It is about representation efficiency and mutation semantics, not language modeling.

Important symbols:
- `StoredDeclsList`: compact container for lookup results under a single `DeclarationName`. Optimized for the common one-declaration case by storing either a `NamedDecl*` directly or a linked `DeclListNode` chain, plus a “has external decls” bit in `PointerIntPair`.
- Key operations:
  - `addOrReplaceDecl`: appends or redeclaration-replaces based on `NamedDecl::declarationReplaces`.
  - `prependDeclNoReplace`: cheap insertion when replacement semantics are not wanted.
  - `remove`, `removeExternalDecls`, `replaceExternalDecls`: maintenance for AST import / module / external source interactions.
  - `erase_if`: central list-rewrite helper that also deallocates `DeclListNode`s through `ASTContext`.
- `StoredDeclsMap`: `SmallDenseMap<DeclarationName, StoredDeclsList, 4>` with a `Previous` back-pointer chain; used as the per-context lookup table.
- `DependentStoredDeclsMap`: extends `StoredDeclsMap` with `FirstDiagnostic`, tying dependent lookup storage to delayed diagnostics.

Dependencies and integration:
- Pulls in `ASTContext`, `Decl*`, `DeclCXX.h`, and `DeclarationName`.
- Uses `ASTContext` memory management for `DeclListNode` allocation/deallocation, so the list representation is arena-managed rather than `new`/`delete`.
- This is the substrate under `DeclContext::lookup`, `buildLookup`, external visible storage completion, and dependent diagnostic handling.

Risks / sharp edges:
- The representation is pointer-tagged and shape-dependent; callers must respect null / single / list forms.
- Replacement semantics depend on `declarationReplaces` and module ownership ordering. Bugs here can surface as duplicate lookup results or incorrect shadowing across modules / AST files.
- `removeExternalDecls` and `replaceExternalDecls` mutate storage while preserving promotion semantics (`VisiblePromoted`); this is subtle module-visibility logic.
- `getASTContext()` assumes list non-emptiness and derives the allocator from an existing decl, so corrupted lists would cascade badly.

Study notes:
- Understand this header as “name-to-chain storage”, not as semantic lookup itself.
- The important invariant is that lookup results remain iteration-friendly while avoiding heap overhead for the common single-decl case.
- Follow with `DeclContext` implementation to see when local lexical lookups are materialized and when external sources are merged in.

## `sources/llvm-project/clang/include/clang/AST/DeclFriend.h`
Dedicated AST model for C++ `friend` declarations plus `CXXRecordDecl` friend iteration helpers.

Important symbols:
- `FriendDecl`: final `Decl` representing either a friend declaration (`NamedDecl*`) or friend type (`TypeSourceInfo*`) via `FriendUnion`.
- Stores:
  - `NextFriend` as a lazily-loaded singly linked list node within a class.
  - `FriendLoc`, optional `EllipsisLoc` for pack expansions.
  - `UnsupportedFriend` flag for currently ignored/underimplemented forms.
  - trailing `TemplateParameterList*` array for outer template parameter lists on certain friend type forms.
- Core queries: `getFriendType`, `getFriendDecl`, `getFriendTypeNumTemplateParameterLists`, `isPackExpansion`, `isUnsupportedFriend`, and `getSourceRange`.
- `CXXRecordDecl::friend_iterator`, `friend_begin/end`, `friends`, `pushFriendDecl` provide class-local traversal over the reverse-built friend chain.

Dependencies and integration:
- Depends on `DeclCXX.h` because friend ownership and iteration are attached to `CXXRecordDecl`.
- Includes `DeclTemplate.h`, `ExternalASTSource.h`, `TypeLoc.h`; source-range logic distinguishes `FunctionDecl`, `FunctionTemplateDecl`, `ClassTemplateDecl`, and `DeclaratorDecl`.
- Serialization/import hooks are first-class via `ASTDeclReader/Writer` and `ASTNodeImporter`.

Risks / sharp edges:
- Friend list order is reverse insertion order (`pushFriendDecl` prepends). Consumers needing source order must not assume iteration order matches lexical order.
- `UnsupportedFriend` is effectively an authorization escape hatch; semantic code must treat it carefully because it means “accepted but not modeled fully”.
- `getSourceRange` is heterogeneous and branches by stored friend kind, so edge cases around templated / elaborated friend types are easy to mishandle.

Study notes:
- The key design is that a friend is attached semantically to the declaring class, not necessarily to the namespace where its named declaration lives.
- When reading class friendship handling elsewhere, remember that the class stores a linked list of `FriendDecl`, not direct `NamedDecl` references only.

## `sources/llvm-project/clang/include/clang/AST/DeclGroup.h`
Small utility header for representing one declaration or a grouped set of declarations uniformly, mainly for parser / AST consumer plumbing.

Important symbols:
- `DeclGroup`: trailing-object holder for `Decl*` array plus `NumDecls`; created through `DeclGroup::Create(ASTContext&, Decl**, unsigned)`.
- `DeclGroupRef`: tagged pointer wrapper that can hold:
  - null,
  - a single `Decl*`,
  - or a `DeclGroup*` with low-bit tagging.
  It exposes `isNull`, `isSingleDecl`, `isDeclGroup`, `getSingleDecl`, `getDeclGroup`, iteration via `begin/end`, and opaque-pointer conversions.
- LLVM specialization `PointerLikeTypeTraits<clang::DeclGroupRef>` makes it usable in pointer-oriented containers / APIs.

Dependencies and integration:
- Only depends on `TrailingObjects` and basic integer/pointer operations; this is intentionally lightweight.
- `ASTContext` participates in allocation of `DeclGroup`, but the header leaves implementation elsewhere.
- This is an infrastructure abstraction used anywhere the frontend wants “one decl or many decls” without paying grouping overhead for the common singleton case.

Risks / sharp edges:
- `DeclGroupRef` manually tags the low bit instead of using `PointerIntPair` because iterator APIs need a stable `Decl**` address in the single-decl case. That design is efficient but brittle if pointer-alignment assumptions ever change.
- `begin/end` return `nullptr` for null groups; callers must be careful not to assume standard container semantics on empty ranges.
- No ownership semantics are encoded here; it is a view / handle type, not a lifetime manager.

Study notes:
- This is a compact transport type, not a semantic node.
- The main thing to remember is why singleton declarations are not forced into heap-allocated groups: parser and AST traffic is dominated by single declarations.

## `sources/llvm-project/clang/include/clang/AST/DeclID.h`
Type-safe declaration-ID abstraction for serialized / deserialized ASTs, separating raw declaration IDs from local-vs-global meaning.

Important symbols:
- `PredefinedDeclIDs`: reserved low IDs for built-in AST entities such as the translation unit, Objective-C builtins, `__builtin_va_list`, `_GUID`, extern `"C"` context, builtin template entries, etc. Comments explicitly note serialization ABI significance.
- `DeclIDBase`: wraps raw `uint64_t` `DeclID` and provides comparisons, validity checks, module-file extraction, and explicit conversion to predefined IDs.
- `LocalDeclID`: ID relative to one serialized module file. Construction is mostly restricted to serializer / reader friends; supports incrementing and reader-based factory methods.
- `GlobalDeclID`: ASTContext-wide ID, encoded as `(module-file-index << 32) | local-id`; convertible to `LocalDeclID`.
- `DeclIDIterator<FromTy, ToTy>`: iterator adaptor for vectors of one ID flavor to another.
- `DenseMapInfo` specializations for `GlobalDeclID` and `LocalDeclID`.

Dependencies and integration:
- Used broadly by lazy AST references such as `LazyDeclPtr` and `ExternalASTSource::getExternalDecl`.
- Closely coupled to `ASTReader`, `ASTWriter`, and `serialization::ModuleFile`.
- Hashing and dense-map support make IDs cheap keys for deserialization tables.

Risks / sharp edges:
- The comment explicitly distinguishes local and global meanings; using the wrong type outside serialization logic would create hard-to-debug cross-module identity bugs.
- Predefined IDs are part of serialization ABI and cannot be renumbered casually.
- The 64-bit layout hardcodes module index in the upper 32 bits and local index below; any evolution has compatibility consequences.

Study notes:
- Read this as a “strong typedef layer” over raw serialized IDs.
- The important conceptual split is: `LocalDeclID` is file-relative, `GlobalDeclID` is ASTContext-relative, and low values are reserved for non-serialized builtins.

## `sources/llvm-project/clang/include/clang/AST/DeclLookups.h`
Inline low-level lookup-range support for iterating every visible name stored in a `DeclContext`.

Important symbols:
- `DeclContext::all_lookups_iterator`: wraps `StoredDeclsMap::iterator` and yields `lookup_result` for each stored `DeclarationName`.
- `operator++` intentionally skips the synthetic `DeclarationName::getUsingDirectiveName()` entry so internal using-directive bookkeeping is not exposed as ordinary lookup results.
- `DeclContext::lookups()`: forces external visible storage completion if needed, builds the lookup table, and returns a `lookups_range`.
- `DeclContext::noload_lookups(bool PreserveInternalState)`: exposes the current lookup table without full external completion, optionally forcing lazy local lexical lookup loading.

Dependencies and integration:
- Depends on `DeclContextInternals.h` storage structures and `ExternalASTSource`.
- Uses `getPrimaryContext()`, `buildLookup()`, `getLookupPtr()`, and lazy-loading hooks defined on `DeclContext`.
- This is the bridge between raw lookup-map storage and API consumers that need to enumerate all names in a context.

Risks / sharp edges:
- `lookups()` may trigger external source population as a side effect, so it is not a pure read.
- `noload_lookups()` can still load local lexical lookups unless `PreserveInternalState` is true; callers need to choose based on whether they want observation or mutation/materialization.
- Skipping using-directive pseudo-entries is an API contract detail; code relying on full internal map contents must use lower-level storage instead.

Study notes:
- The main distinction is eager/complete enumeration (`lookups`) versus minimally invasive inspection (`noload_lookups`).
- Pair this with `StoredDeclsMap` from `DeclContextInternals.h` to understand the full name-lookup data flow.
