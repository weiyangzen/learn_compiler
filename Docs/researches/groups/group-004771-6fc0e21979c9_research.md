## `sources/llvm-project/clang/include/clang/AST/ExprObjC.h`
- Purpose: declares Objective-C-specific `Expr` AST nodes, covering literals (`@"..."`, `@42`, `@[]`, `@{}`), selector/protocol/encode expressions, ivar/property/subscript references, message sends, ARC helper expressions, bridging casts, and availability checks.
- Important symbols: `ObjCObjectLiteral` centralizes constant-initializer/global-allocation state; `ObjCArrayLiteral`, `ObjCDictionaryLiteral`, and `ObjCMessageExpr` use `llvm::TrailingObjects` for compact variable-sized storage; `ObjCPropertyRefExpr` packs explicit-vs-implicit property resolution and getter/setter messaging flags into `PointerIntPair`; `ObjCMessageExpr` encodes receiver kind, selector/method, selector-location strategy, and argument array in one node.
- Dependencies/configuration: tightly coupled to `Expr`, `DeclObjC`, `SelectorLocationsKind`, `ComputeDependence`, `SourceLocation`, `VersionTuple`, and LLVM pointer/tag utilities. Many constructors call `computeDependence(this)`, so template/instantiation state is part of node formation, not a later pass.
- Integration role: this is the AST surface that Sema, serialization, AST dumping, ARC analysis, and CodeGen consume for Objective-C semantics. Friend declarations to `ASTStmtReader`/`Writer` show these nodes are serialized/deserialized directly and must preserve exact layout conventions.
- Risks: multiple nodes rely on `reinterpret_cast`-based child iteration and fixed trailing layout assumptions; `ObjCDictionaryLiteral::children()` even `static_assert`s `KeyValuePair` size. `ObjCPropertyRefExpr` and `ObjCMessageExpr` multiplex different receiver/storage modes into tagged pointers, so misuse can silently corrupt interpretation.
- Study notes: trace receiver modeling differences across `ObjCPropertyRefExpr`, `ObjCSubscriptRefExpr`, and `ObjCMessageExpr`; those abstractions explain how dot syntax, subscripting, and message sends lower into pseudo-objects and method dispatch.

## `sources/llvm-project/clang/include/clang/AST/ExprOpenMP.h`
- Purpose: defines OpenMP-specific expression nodes for array shaping (`OMPArrayShapingExpr`) and OpenMP 5 iterators (`OMPIteratorExpr`).
- Important symbols: `OMPArrayShapingExpr` stores dimensions, base expression, and per-dimension bracket ranges in trailing storage; `OMPIteratorExpr` stores iterator decls, `begin:end[:step]` triplets, punctuation locations, and `OMPIteratorHelperData` for normalized counter/update machinery.
- Dependencies/configuration: depends only on `Expr` plus `ComputeDependence`; variable-sized storage again uses `TrailingObjects`, and the helper structs expose exactly what later lowering needs (`CounterVD`, `Upper`, `Update`, `CounterUpdate`).
- Integration role: these nodes are the semantic representation for OpenMP syntax that is richer than ordinary C/C++ expressions and must survive AST traversal/serialization before lowering to loop/control constructs.
- Risks: all indexing into iterator/range storage is offset-based and manually encoded through enum offsets; off-by-one or mismatched `NumIterators`/`NumDims` would misinterpret memory. `children()` exposes only expression ranges, not helper decls/metadata, so AST consumers must know helpers live outside normal child traversal.
- Study notes: `OMPIteratorHelperData` is the key to understanding how user-written iterator ranges become normalized iteration spaces for later transformation.

## `sources/llvm-project/clang/include/clang/AST/ExternalASTMerger.h`
- Purpose: declares an `ExternalASTSource` implementation that merges declarations and types from multiple source `ASTContext`/`FileManager` pairs into one target AST.
- Important symbols: `ImporterVector` owns one `ASTImporter` per source; `OriginMap` records `DeclContext` provenance overrides; `ImporterSource` models source context, file manager, origin overrides, temporary lifetime, and upstream merger chaining; `SharedState` is shared across all importers targeting the same TU.
- Dependencies/configuration: built on `ASTImporter`, `ASTImporterSharedState`, and `ExternalASTSource`. Logging is optional through `llvm::raw_ostream *LogStream`, with `LoggingEnabled()` defined as `LogStream != &llvm::nulls()`.
- Integration role: serves lazy cross-AST lookup/completion requests (`FindExternalVisibleDeclsByName`, lexical decls, type completion) and propagates/forwards origin information when merged ASTs themselves import from other merged ASTs.
- Risks: correctness depends on accurate `Origins` bookkeeping when name lookup would otherwise find the wrong `DeclContext`; removing sources can leave incomplete contexts if callers do not manage lifetimes carefully. Multiple importers sharing one target make duplicate-source avoidance and importer selection important invariants.
- Study notes: follow `MaybeRecordOrigin`, `ForceRecordOrigin`, and `ForEachMatchingDC` when studying lookup behavior; the header explicitly documents the three origin-resolution cases that drive the design.

## `sources/llvm-project/clang/include/clang/AST/ExternalASTSource.h`
- Purpose: defines the abstract lazy-loading interface for declarations, types, statements, visible names, layouts, and metadata that come from external AST providers such as PCH/modules/debugger sources.
- Important symbols: large virtual surface for declaration/type resolution, lazy statement/base/initializer loading, visible/lexical decl completion, redecl/type completion, module lookup, and record layout override. `CurrentGeneration` tracks lazy extensions to existing entities.
- Dependencies/configuration: uses ref-counting, `DeclarationName`, `DeclContextLookupResult`, `DenseMap`, `PointerUnion`, and `SmallVector`. The generation model is exposed to `LazyGenerationalUpdatePtr`, while offset-backed deserialization is exposed via `LazyOffsetPtr`.
- Integration role: foundational extension point used across Clang to keep ASTs partially materialized. `LazyDeclPtr`, `LazyDeclStmtPtr`, `LazyCXXCtorInitializersPtr`, `LazyCXXBaseSpecifiersPtr`, and `LazyVector` are reusable storage patterns layered on top of this API.
- Risks: lazy pointer machinery uses tagged in-place storage with endianness-sensitive byte access and placement-new tricks; it is compact but fragile. Generation-based caches only update when callers consult `get()`, so stale data is possible if clients bypass that path.
- Study notes: distinguish two patterns here: offset-backed lazy materialization (`LazyOffsetPtr`) versus generational recomputation (`LazyGenerationalUpdatePtr`). `LazyVector` is also worth studying because it preserves source order across externally loaded and locally appended elements.

## `sources/llvm-project/clang/include/clang/AST/FormatString.h`
- Purpose: public API for parsing and semantically analyzing `printf`/`scanf`-family format strings, including Objective-C and platform extensions.
- Important symbols: shared parser model lives in `analyze_format_string` (`OptionalFlag`, `LengthModifier`, `ConversionSpecifier`, `ArgType`, `OptionalAmount`, `FormatSpecifier`, `FormatStringHandler`); specialized fronts are `analyze_printf::PrintfSpecifier` and `analyze_scanf::ScanfSpecifier`.
- Dependencies/configuration: depends on `CanonicalType`, `ASTContext`, `TargetInfo`, `LangOptions`, and raw string slices (`const char *`, `StringRef`) rather than AST nodes. Numerous extension points are encoded in enums: Apple, GNU, MSVCRT, FreeBSD, C23, fixed-point, Objective-C, `os_log`-related privacy/mask modifiers.
- Integration role: underpins compile-time diagnostics for malformed format strings, type mismatches, positional arguments, width/precision argument validation, and special APIs like `os_log`.
- Risks: parsing is intentionally low-level and pointer-based; many invariants rely on positions inside the original buffer staying valid. The compatibility model is nuanced: `ArgType::MatchKind` distinguishes benign promotions, pedantic mismatches, signedness issues, and likely-confusion cases, so consumers must not collapse it to simple boolean success/failure.
- Study notes: the split between syntax (`Parse*`) and semantic argument typing (`getArgType`, `matchesType`, `fixType`) is the main mental model. `FormatStringHandler` is the callback seam used by different diagnostics layers.

## `sources/llvm-project/clang/include/clang/AST/GlobalDecl.h`
- Purpose: defines `GlobalDecl`, a compact key for “what global entity is being named/emitted”, including constructors/destructors, GPU kernel references, dynamic-init stubs, and plain functions/variables.
- Important symbols: `Value` is a `PointerIntPair<const Decl *, 3>` holding the decl plus ctor/dtor/kernel/stub discriminator; `MultiVersionIndex` tracks function multiversion variants separately. Supporting enums are `DynamicInitKind` and `KernelReferenceKind`.
- Dependencies/configuration: depends on many declaration classes and attributes (`CUDAGlobalAttr`, `DeviceKernelAttr`, OpenMP/OpenACC/ObjC decls). `DenseMapInfo<GlobalDecl>` allows use as a hash key.
- Integration role: this is a cross-cutting ABI/codegen identifier used by mangling, parent-local-entity lookup, name generation, and emission decisions. The comment names external maintenance points that must be updated when a new `GlobalDecl` flavor is added.
- Risks: semantic overloading is dense; the same integer bits mean ctor kind, dtor kind, kernel reference kind, or dynamic-init kind depending on the `Decl` subclass. `getAsOpaquePtr()` omits `MultiVersionIndex`, while equality includes it, so opaque-pointer round-tripping is intentionally lossy for that field.
- Study notes: understand `GlobalDecl` as “decl + ABI flavor”. The invariants around constructors, destructors, and kernels explain why plain `Decl*` is insufficient for mangling/emission.

## `sources/llvm-project/clang/include/clang/AST/HLSLResource.h`
- Purpose: shared HLSL helper utilities for reasoning about resource bindings, dimensions, counter handles, and generated names for embedded resources.
- Important symbols: `hlsl::ResourceBindingAttrs` unifies DX-style register binding and SPIR-V Vulkan binding attrs; `getResourceDimensions()` maps DXIL resource dimensions to scalar dimension counts; `hasCounterHandle()` inspects record layout conventions for counter resources; `EmbeddedResourceNameBuilder` incrementally constructs stable synthetic names.
- Dependencies/configuration: depends on `ASTContext`, HLSL-specific attrs, `TargetInfo` triple checks, and LLVM HLSL/DXIL resource enums. SPIR-V behavior is conditional on target triple.
- Integration role: bridges Sema and CodeGen for resource metadata, especially when resources are embedded within structs/classes and need globally stable synthesized names or implicit binding ordering.
- Risks: `ResourceBindingAttrs` mixes explicit and implicit binding state, including mutable assignment of implicit order IDs through attrs; callers must respect assertions around explicitness and counter IDs. `hasCounterHandle()` hard-codes a layout convention that the second field is the counter resource handle.
- Study notes: `EmbeddedResourceNameBuilder` is likely ABI-relevant for matching declarations and uses across phases, so delimiter choices (`::`, `.`, array indices) matter beyond just diagnostics.

## `sources/llvm-project/clang/include/clang/AST/IgnoreExpr.h`
- Purpose: header-only utilities for stripping syntactic/implicit wrapper nodes from expressions until a fixed point.
- Important symbols: `IgnoreExprNodes` generic fixed-point combinator; single-step helpers for specific wrapper classes such as implicit casts, all casts, lvalue casts, base casts, parens, `MaterializeTemporaryExpr`, `CXXBindTemporaryExpr`, builtin `__builtin_expect`, elidable constructors, and logical-not.
- Dependencies/configuration: depends on `Expr.h` and `ExprCXX.h`; implemented entirely with `dyn_cast` and small semantic checks (`CastKind`, `GenericSelectionExpr` dependence, postfix operator shape).
- Integration role: normalizes expressions for diagnostics, analyses, matchers, and transforms that care about the underlying semantic operand rather than wrapper nodes introduced by parsing/Sema.
- Risks: the helpers encode policy, not just mechanics; different functions deliberately skip different wrapper sets. The `FIXME` in `IgnoreImplicitCastsExtraSingleStep` documents behavior drift relative to `IgnoreParenImpCasts()`, so consumers must choose carefully.
- Study notes: this file is best read as a menu of normalization policies. The fixed-point template makes it easy to compose custom stripping behavior without duplicating loops.

## `sources/llvm-project/clang/include/clang/AST/InferAlloc.h`
- Purpose: declares allocation-type inference helpers for allocation call expressions.
- Important symbols: `inferPossibleType(const CallExpr*, const ASTContext&, const CastExpr*)` infers an allocated type from a call, and `getAllocTokenMetadata(QualType, const ASTContext&)` extracts the metadata needed to build an LLVM allocation-token ID.
- Dependencies/configuration: lightweight interface over `ASTContext`, `Expr`, and `llvm::AllocTokenMetadata`.
- Integration role: provides AST-level support for allocation analysis and downstream allocation-token generation without forcing callers to understand inference details.
- Risks: the interface is intentionally narrow and returns `QualType` / `optional` only; ambiguity and failure are part of the contract. Since no implementation is shown, callers should not assume broad coverage beyond supported allocation-call patterns.
- Study notes: this header is an integration seam to LLVM allocation-token infrastructure; follow users of `AllocTokenMetadata` to see what precision is required from the inference.

## `sources/llvm-project/clang/include/clang/AST/JSONNodeDumper.h`
- Purpose: implements JSON AST dumping for declarations, statements, types, comments, template arguments, attributes, clauses, and APValues.
- Important symbols: `NodeStreamer` manages deferred child emission into nested JSON arrays/objects; `JSONNodeDumper` combines many visitor bases to serialize node-local details; `JSONDumper` is the traversal adapter that handles higher-level template/redecl traversal patterns.
- Dependencies/configuration: depends on broad AST visitor infrastructure, comment visitors, `ASTNameGenerator`, `PrintingPolicy`, and `llvm::json::OStream`. Location emission is source-manager aware and tracks filename/line reuse state.
- Integration role: this is Clang’s structured AST inspection path, useful for tooling and diagnostics where plain text dumps are insufficient. It serializes semantic references (`createBareDeclRef`, `createQualType`, cast paths, access specifiers) rather than just syntax.
- Risks: output stability is explicitly not promised across major releases. `NodeStreamer` uses deferred lambdas and implicit `"inner"` arrays, so modifying traversal structure can easily change emitted JSON shape. Template specialization dumping contains explicit workarounds for redecl ranges yielding less-specific types.
- Study notes: distinguish `JSONNodeDumper` (node payload writer) from `JSONDumper` (AST traversal policy). The many `Visit*` declarations indicate this is effectively the JSON formatting backend for the AST visitor stack.

## `sources/llvm-project/clang/include/clang/AST/LambdaCapture.h`
- Purpose: defines the compact value type describing a single lambda capture.
- Important symbols: `LambdaCapture` stores either a captured `ValueDecl*`, a `this` capture, or a VLA-bound capture in `PointerIntPair<Decl*,3>`, with bits for implicitness, by-copy, and `this` discrimination; source location and pack-expansion ellipsis are stored separately.
- Dependencies/configuration: depends on `Decl.h`, `Basic/Lambda.h`, and LLVM pointer-tag storage.
- Integration role: used by lambda AST nodes/Sema/serialization to preserve capture kind, spelling, and source-loc details without needing a heavyweight node type.
- Risks: meaning depends on both pointer-nullness and bit flags; a null pointer is overloaded between `this` capture and VLA capture. `getCapturedVar()` asserts on misuse, so consumers must branch with `capturesVariable()/capturesThis()/capturesVLAType()` first.
- Study notes: `getCaptureKind()` is the semantic classifier, but the actual storage model is optimized for compactness. Pack-expansion support is explicit and separate from ordinary captures.

## `sources/llvm-project/clang/include/clang/AST/LexicallyOrderedRecursiveASTVisitor.h`
- Purpose: provides a `RecursiveASTVisitor` variant that preserves lexical declaration order for cases where normal AST ownership/traversal order does not.
- Important symbols: overrides `TraverseObjCImplementationDecl`, `TraverseObjCCategoryImplDecl`, and `TraverseDeclContextHelper`; tracks `LexicallyNestedDeclarations` gathered after an Objective-C implementation but lexically inside it; offers `getStmtChildren(CXXOperatorCallExpr*)` that swaps operator/operand order for lexical visitation.
- Dependencies/configuration: built on `RecursiveASTVisitor` and `SourceManager::isBeforeInTranslationUnit`. Uses `SmallVector` only for temporarily gathered nested decls.
- Integration role: fixes traversal semantics for tools that depend on source order, especially around Objective-C implementations whose contained non-ObjC decls are stored outside the implementation AST subtree.
- Risks: the current implementation does not fully interleave gathered nested declarations with declarations physically stored inside the implementation; it only preserves lexical parentage, not perfect lexical ordering. Post-order traversal is explicitly unsupported.
- Study notes: this is a policy adapter, not a new traversal framework. The ObjC implementation case is the motivating example and the main thing to test mentally.

## `sources/llvm-project/clang/include/clang/AST/LocInfoType.h`
- Purpose: defines `LocInfoType`, a transient wrapper that pairs a `QualType` with `TypeSourceInfo*` from parsing.
- Important symbols: custom `TypeClass` value `LocInfo = Type::TypeLast + 1`; `DeclInfo` stores source info; `getType()` returns the wrapped canonical type; `getAsStringInternal` customizes printing.
- Dependencies/configuration: depends only on `Type.h`; construction is private and `Sema` is friended, reinforcing that this is parser/Sema plumbing rather than a general semantic type.
- Integration role: preserves parsed source-location/type-spelling information while shuttling types between Parser and Sema before they settle into normal type-system entities.
- Risks: it explicitly “will not participate in the type system semantics”; treating it like a real semantic type would be wrong. The custom `TypeClass` extends the normal enum range and relies on fitting in `Type`’s encoding.
- Study notes: think of this as an ephemeral carrier for `TypeSourceInfo`, not a user-visible type node.

## `sources/llvm-project/clang/include/clang/AST/Mangle.h`
- Purpose: declares the ABI-specific name mangling interfaces and helpers used across Clang.
- Important symbols: free `mangleObjCMethodName(...)`; abstract `MangleContext` with state for block IDs and anonymous struct numbering; concrete ABI subclasses `ItaniumMangleContext` and `MicrosoftMangleContext`; `ASTNameGenerator` convenience wrapper for producing one or all manglings for a `Decl`.
- Dependencies/configuration: depends on `GlobalDecl`, ABI enums, RTTI/vtable/thunk-related decls, diagnostics, and raw streams. The interface surface is broad: C++ names, thunks, RTTI, literals, ObjC methods, blocks, static guards, thread-local helpers, SEH artifacts, module initializers, and canonical type names.
- Integration role: central ABI boundary between AST semantics and emitted symbol names/debug names/tooling names. `GlobalDecl` is a major input because ctor/dtor/kernel flavor changes mangling.
- Risks: numbering state (`GlobalBlockIds`, `LocalBlockIds`, `AnonStructIds`, `FuncAnonStructSize`) is contextful and must be reset appropriately (`startNewFunction`). ABI differences are substantial; callers must use the right derived context instead of assuming uniform capabilities.
- Study notes: split the file into three layers: generic context/state, Itanium-only entry points, Microsoft-only entry points. `ASTNameGenerator` is a tooling-friendly façade over the lower-level mangler API.

## `sources/llvm-project/clang/include/clang/AST/MangleNumberingContext.h`
- Purpose: abstracts numbering of lambdas, blocks, and local statics for mangling.
- Important symbols: pure virtual `getManglingNumber` overloads for lambda call operators, blocks, vars, and tags; `getStaticLocalNumber`; optional `getDeviceManglingNumber`; built-in `LambdaIndex`/`getNextLambdaIndex()` sequence for module deduplication.
- Dependencies/configuration: minimal header, only forward declarations plus intrusive ref-count support elsewhere.
- Integration role: decouples numbering policy from mangler implementation, especially where ABI rules or device/host dual-numbering differ.
- Risks: numbering must be stable and source-order aware; the interface leaves policy entirely to implementations, so mismatched implementations can produce ABI differences. `getNextLambdaIndex()` is explicitly not ABI-dependent and serves a different purpose from mangling numbers.
- Study notes: keep “mangling number” and “lambda index” separate; the file calls that distinction out.

## `sources/llvm-project/clang/include/clang/AST/NSAPI.h`
- Purpose: caches and exposes Foundation/Objective-C API identifiers and selectors used by semantic analysis.
- Important symbols: enum families for class IDs and well-known method groups (`NSString`, `NSArray`, `NSDictionary`, `NSSet`, `NSNumber`); helpers to lazily intern selectors/identifiers; predicates for encoding constants, typedef identities (`BOOL`, `NSInteger`, `NSUInteger`), macro definition, and subclass relationships.
- Dependencies/configuration: depends on `ASTContext`, `IdentifierTable`, `Selector`, Objective-C interface decls, and expressions. The class owns mutable caches of `IdentifierInfo*` and `Selector`.
- Integration role: gives Sema/analysis code canonical access to Foundation spellings without hardcoding repeated selector construction logic everywhere, especially for literals, subscripting, boxing, and API-specific diagnostics.
- Risks: behavior is name-based and assumes the relevant Foundation APIs/macros/typedefs are present with expected spellings. Caches are mutable and lazily initialized, so thread-safety is not implied by this interface.
- Study notes: the method-kind enums effectively document which Cocoa APIs Clang treats specially. `getNSNumberFactoryMethodKind(QualType)` is a useful bridge from C type semantics to Objective-C literal lowering.

## `sources/llvm-project/clang/include/clang/AST/NestedNameSpecifier.h`
- Purpose: completes inline implementation details for `NestedNameSpecifier` and `NestedNameSpecifierLoc`.
- Important symbols: `getKind()` decodes stored-vs-flag forms; namespace prefixes are stored in several encodings (`NamespaceOrSuper`, `NamespaceWithGlobal`, `NamespaceWithNamespace`) to avoid extra allocation; `getCanonical()` canonicalizes namespace/type qualifiers; `NestedNameSpecifierLoc` computes packed source-location layout and ranges.
- Dependencies/configuration: depends on `Decl`, `Type`, `TypeLoc`, and the base header’s storage format. DenseMap specializations are provided for both `NestedNameSpecifier` and `NestedNameSpecifierLoc`.
- Integration role: this is the inline decoding/canonicalization layer for C++ qualified-name prefixes used pervasively by parsing, name lookup, templates, and diagnostics.
- Risks: storage is tightly bit-packed and relies on specific low-bit availability; `llvm_unreachable` guards many invalid combinations rather than recovering. Location layout computation is manual and varies by qualifier kind, so any future storage-kind change must update these helpers consistently.
- Study notes: read this together with `NestedNameSpecifierBase.h`; the base header defines the representation, this one defines most observable behavior.

## `sources/llvm-project/clang/include/clang/AST/NestedNameSpecifierBase.h`
- Purpose: defines the core representation of C++ nested-name-specifiers and source-location builders.
- Important symbols: `NestedNameSpecifier` stores either special flags (`Null`, `Global`, `Invalid`) or tagged pointers to `Type`, namespace forms, or Microsoft `__super`; `NamespaceAndPrefixStorage` interns namespace+prefix pairs; `NestedNameSpecifierLoc` and `NestedNameSpecifierLocBuilder` pack source-location payloads for full qualifiers.
- Dependencies/configuration: depends on dependence flags, diagnostics streaming, `FoldingSet`, pointer-like traits, and `TypeLoc`. `NumLowBitsAvailable` exposes pointer-tagging constraints to LLVM utilities.
- Integration role: this is the canonical AST representation for qualified-name prefixes, including printing, dependence classification, canonicalization hooks, and location construction for parser/Sema.
- Risks: representation is compact but subtle: pointer bits encode kind, some namespace forms inline global/null prefix cases, and source-location buffers are manually allocated/copied/freed. `NestedNameSpecifierLocBuilder` intentionally uses raw buffers because other parser structures rely on memcpy-ability.
- Study notes: the design trades simplicity for interning and compactness. The distinction between semantic representation (`NestedNameSpecifier`) and location-augmented representation (`NestedNameSpecifierLoc`) is central.

## `sources/llvm-project/clang/include/clang/AST/NonTrivialTypeVisitor.h`
- Purpose: header-only CRTP visitors for branching on non-trivial destruction/default-initialization/copy semantics of `QualType`.
- Important symbols: `DestructedTypeVisitor`, `DefaultInitializedTypeVisitor`, and `CopiedTypeVisitor<IsMove>` dispatch on `QualType`’s destruction / primitive default-init / primitive copy enums to derived hooks like `visitARCStrong`, `visitStruct`, `visitPtrAuth`, `visitVolatileTrivial`, etc.
- Dependencies/configuration: depends only on `Type.h` and `QualType`’s semantic classification APIs.
- Integration role: gives codegen/semantic lowering a reusable way to implement operations over ARC, non-trivial C structs, C++ destructors, pointer-auth copies, and trivial cases without repeating switch logic.
- Risks: derived visitors must implement the right hook surface; missing hooks become compile errors or semantic omissions. `CopiedTypeVisitor` also calls `preVisit` before dispatch, so derived classes must know that extra extension point exists.
- Study notes: these are classification visitors, not AST visitors. They encode Clang’s internal taxonomy of “non-trivial for primitive operation X”.

## `sources/llvm-project/clang/include/clang/AST/ODRDiagsEmitter.h`
- Purpose: declares the diagnostic engine for reporting One Definition Rule mismatches between merged/module-loaded declarations.
- Important symbols: overloads of `diagnoseMismatch` for functions, enums, records, ObjC interfaces, and ObjC protocols; `ODRMismatchDecl` categorizes subdeclaration differences; `DiffResult` captures the first detected mismatch pair/type; many `diagnoseSubMismatch*` helpers refine diagnostics for fields, typedefs, vars, ObjC methods/properties/protocol lists.
- Dependencies/configuration: depends on `ASTContext`, ObjC/C++ decls, diagnostics, and language options. Some overloads accept pre-merge definition data snapshots for comparing already-merged declarations.
- Integration role: converts structural ODR-hash/diff findings into user-facing module/merge diagnostics with module ownership context.
- Risks: quality of diagnostics depends on accurate subdecl hashing and ordering from elsewhere; when detailed mismatch classification fails, it falls back to generic “unexpected” diagnostics. The API assumes callers understand when definition data has already merged and must provide preserved secondary data.
- Study notes: this header is the reporting side of ODR checking. Pair it mentally with `ODRHash.h`, which provides the structural comparison inputs.

## `sources/llvm-project/clang/include/clang/AST/ODRHash.h`
- Purpose: declares `ODRHash`, a stable, pointer-independent hash builder for AST content used to detect ODR violations across modules/runs.
- Important symbols: specialized entry points for `CXXRecordDecl`, `RecordDecl`, `ObjCInterfaceDecl`, `FunctionDecl`, `EnumDecl`, and `ObjCProtocolDecl`; generic `AddDecl`, `AddType`, `AddStmt`, `AddTemplateArgument`, etc.; internal `DeclNameMap`, deferred `Bools`, and `FoldingSetNodeID`.
- Dependencies/configuration: depends on declaration names, types, template machinery, `NestedNameSpecifier`, statements, and APValues. Stability is achieved by hashing content and assigning map indices rather than using raw pointers.
- Integration role: structural fingerprinting for cross-module consistency checking, especially for declarations whose semantic identity must match exactly.
- Risks: hash quality depends on consistent traversal policy and coverage of all semantically relevant fields; omissions lead to false negatives, over-inclusion can lead to noisy mismatches. `isSubDeclToBeProcessed` is a crucial filter determining which nested decls participate.
- Study notes: `CalculateHash()` folds deferred booleans at the end to shrink the main ID footprint. The specialized `Add*Decl` methods are intended for ODR checking and compare more than generic `AddDecl`.

## `sources/llvm-project/clang/include/clang/AST/OSLog.h`
- Purpose: defines AST-side analysis for computing the runtime buffer layout used by `os_log()` / `os_trace()` builtins.
- Important symbols: `OSLogBufferItem` models one serialized argument slot with kind, expression, size, privacy flags, and optional mask type; `OSLogBufferLayout` aggregates items and computes total size plus summary/argument-count bytes; `computeOSLogBufferLayout(...)` is the entry point.
- Dependencies/configuration: depends on `ASTContext`, `Expr`, and `CharUnits`. Item kinds align with format-string analysis concepts: scalar, count, string, raw pointer, ObjC object, wide string, errno, and mask.
- Integration role: bridges format-string semantic analysis to concrete ABI/runtime buffer serialization for Apple logging builtins, including privacy metadata and non-scalar-copy behavior.
- Risks: buffer protocol is byte-encoded (`descriptor` and `size` bytes per item), so kind/flag changes are ABI-sensitive. `os_trace()` permits only scalar items, while `os_log()` supports richer items; callers must enforce the stricter mode elsewhere.
- Study notes: the header makes the on-wire model clear: 2-byte header, then per-item descriptor/size/data. Privacy and “non-scalar or mask” summary bits are derived from item properties, not stored independently.
