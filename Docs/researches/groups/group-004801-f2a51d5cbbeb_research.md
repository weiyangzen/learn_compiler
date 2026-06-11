## `sources/llvm-project/clang/include/clang/Edit/Commit.h`
Purpose: declares `clang::edit::Commit`, a staging object for source edits before they are applied to an `EditedSource` or emitted directly from source manager state.

Important symbols/configuration:
- `EditKind` distinguishes `Act_Insert`, `Act_InsertFromRange`, and `Act_Remove`.
- `Edit` stores both source-facing locations (`OrigLoc`) and normalized file offsets (`Offset`, `InsertFromRangeOffs`, `Length`), plus insertion ordering via `BeforePrev`.
- Constructors support either a live `EditedSource &` sink or standalone validation against `SourceManager`/`LangOptions`/`PPConditionalDirectiveRecord`.
- `IsCommitable` gates whether queued edits are valid; `CachedEdits` preserves edit order.

Dependencies:
- Relies on Clang source abstractions (`SourceLocation`, `CharSourceRange`, `SourceManager`, `LangOptions`) and edit-local `FileOffset`.
- `PPConditionalDirectiveRecord` suggests edit validation is preprocessor-aware.
- Uses `llvm::BumpPtrAllocator` to own copied insertion text.

Integration role:
- Public helpers (`insert*`, `remove`, `replace*`, `insertWrap`) normalize higher-level refactor operations into cached primitive edits.
- Private `can*` methods separate edit legality checks from `add*`/`commit*` mutation.

Risks:
- Macro-boundary editing is delicate; dedicated `isAtStartOfMacroExpansion`/`isAtEndOfMacroExpansion` shows expansion handling is a core hazard.
- Multiple insertions at same offset depend on `beforePreviousInsertions`; ordering bugs would change emitted text.
- Standalone commits versus commits attached to `EditedSource` imply two execution paths to keep behaviorally aligned.

Study notes:
- Read this with `EditedSource.h`; `Commit` is the validation/planning layer, not the rewrite store.
- The overload set makes token-range vs char-range semantics explicit, which matters for off-by-one/token-end behavior.

## `sources/llvm-project/clang/include/clang/Edit/EditedSource.h`
Purpose: holds the accumulated, file-normalized rewrite state after one or more `Commit`s are accepted.

Important symbols/configuration:
- `FileEdit` models one edit slot at a `FileOffset` with inserted `Text` and optional `RemoveLen`.
- `FileEditsTy = std::map<FileOffset, FileEdit>` keeps edits ordered by file and offset.
- Macro handling state lives in `ExpansionToArgMap`, `CurrCommitMacroArgExps`, and `MacroArgUse`, which tracks identifier use through macro argument expansions.
- `IdentTable` plus `StrAlloc` indicate the class interns identifiers/text during rewrite processing.

Dependencies:
- Uses `Commit` as input, `EditsReceiver` as output, and the same Clang source/preprocessor context as `Commit`.
- Depends on `FileOffset` total ordering for stable rewrite sequencing.

Integration role:
- `commit(const Commit&)` is the handoff from validated edit batch to persistent rewrite state.
- `applyRewrites(EditsReceiver&, bool adjustRemovals)` externalizes edits without exposing internal storage.
- `clearRewrites()` resets accumulated state for reuse.

Risks:
- Macro argument deconstruction is stateful across a commit (`startingCommit`/`finishedCommit`), so partial failure or ordering mistakes could corrupt expansion tracking.
- `std::map<FileOffset,...>` implies overlapping edits must be resolved carefully; APIs shown here do not expose conflict policy.
- `adjustRemovals` indicates removal ranges may need post-processing, a likely source of subtle source-location drift.

Study notes:
- This is the durable rewrite engine; compare its `commitInsert*`/`commitRemove` names with similarly named `Commit` methods to separate “validation/staging” from “storage/application”.
- `copyString(const Twine&)` signals edit text is expected to outlive temporary builders.

## `sources/llvm-project/clang/include/clang/Edit/EditsReceiver.h`
Purpose: minimal callback interface for consuming finalized rewrites.

Important symbols/configuration:
- Pure virtual `insert(SourceLocation, StringRef)` and `replace(CharSourceRange, StringRef)`.
- Default `remove(CharSourceRange)` is specified to delegate to `replace(..., "")`.

Dependencies:
- Only depends on Clang source range/location types and `StringRef`.

Integration role:
- `EditedSource::applyRewrites` can target any implementation of this interface, decoupling rewrite computation from output policy.

Risks:
- The abstraction is intentionally small; receivers must define their own ordering/conflict assumptions.
- `remove` being sugar over `replace` means receivers that special-case removals need to override it explicitly.

Study notes:
- Good seam for tests or alternative rewrite backends.
- Header comment title is stale (`EditedSource.h`), a tiny maintenance smell.

## `sources/llvm-project/clang/include/clang/Edit/FileOffset.h`
Purpose: small value type representing a file identity plus byte offset, used as the normalization key for edits.

Important symbols/configuration:
- Stores `FileID FID` and `unsigned Offs`.
- `getWithOffset` derives shifted offsets without mutating the original.
- Comparison operators are defined via `std::tie(FID, Offs)`.

Dependencies:
- Depends only on Clang `FileID`/`SourceLocation` support.

Integration role:
- Serves as the ordering and lookup key in `EditedSource` and the normalized coordinate system in `Commit::Edit`.

Risks:
- Uses raw `unsigned` offsets; arithmetic overflow is not guarded here.
- Ordering semantics assume `FileID` ordering is suitable for cross-file map ordering.

Study notes:
- This is intentionally tiny but central: most edit APIs eventually collapse source locations into this type.

## `sources/llvm-project/clang/include/clang/Edit/Rewriters.h`
Purpose: declares specialized Objective-C source-to-source rewrite helpers.

Important symbols/configuration:
- `rewriteObjCRedundantCallWithLiteral`
- `rewriteToObjCLiteralSyntax`
- `rewriteToObjCSubscriptSyntax`

Dependencies:
- Tied to Objective-C AST nodes (`ObjCMessageExpr`, `ObjCMethodDecl`, `ObjCInterfaceDecl`, `ObjCProtocolDecl`), Cocoa knowledge via `NSAPI`, and edit application via `Commit`.
- `rewriteToObjCLiteralSyntax` optionally consults `ParentMap`.

Integration role:
- High-level refactoring entry points built on top of `Commit`.

Risks:
- This header exposes no contracts beyond `bool`; failure reasons and partial-edit behavior are hidden in implementation.
- Heavy specialization means callers need correct AST and Foundation semantic context.

Study notes:
- This is a declaration-only facade; the real behavior is elsewhere.
- Presence under `clang/Edit` shows `Commit` is intended for semantic refactorings, not only raw text patching.

## `sources/llvm-project/clang/include/clang/ExtractAPI/API.h`
Purpose: core data model for ExtractAPI. It defines the record hierarchy used to represent symbols, parent/child relationships, templates, comments, and the owning `APISet`.

Important symbols/configuration:
- `Template` captures template parameter metadata; current constructors only collect `TemplateTypeParmDecl`-style parameters and skip null/non-type/template-template params visible through the generic list.
- `SymbolReference` is the lightweight cross-symbol link (`Name`, `USR`, `Source`, optional `Record`).
- `APIRecord` is the abstract base with `RecordKind`, identifier fields, location/availability/linkage, doc comments, declaration fragments, display kind, and a single-parent `NextInContext` chain.
- `RecordContext` is a manual child-list abstraction for record kinds that can own children.
- Large concrete hierarchy covers namespaces, tags, fields, functions, methods, Objective-C containers/members, macros, typedefs, templates, and specializations.
- `APISet` owns records in a `BumpPtrAllocator`, indexes them by USR, and tracks top-level records.

Dependencies:
- Pulls from Clang AST availability/comments/decls, ExtractAPI declaration fragments, LLVM RTTI/casting, allocator support, and target triple/language metadata.
- Cast support at the bottom integrates `RecordContext` with LLVM `dyn_cast`/`cast` infrastructure.

Integration role:
- This is the central interchange format between AST traversal (`ExtractAPIVisitor`) and serializers (`SymbolGraphSerializer`).
- `APISet::createRecord` both interns records and links them into parent contexts or top-level storage.

Risks:
- Ownership is custom: destructors run through `unique_ptr` deleters while storage comes from `BumpPtrAllocator`; adding new record types requires respecting this pattern.
- `createRecord` returns an existing record if USR already exists, then `dyn_cast<RecordTy>` may yield `nullptr` on type mismatch; callers must assume USR uniqueness by semantic kind.
- `RecordContext` chaining is intrusive and singly linked, so removal/steal correctness matters.
- Template extraction visible here is partial and may omit non-type/template-template parameters unless handled elsewhere.

Study notes:
- Start with `APIRecord`, `RecordContext`, and `APISet::createRecord`; the rest of the file is mostly domain-specific subclasses carrying extra payload.
- `KindForDisplay` is separate from concrete `Kind`, which is important for presenting C++ records as `struct`/`union` even when stored as `CXXClass` variants.

## `sources/llvm-project/clang/include/clang/ExtractAPI/APIIgnoresList.h`
Purpose: defines ignore-list loading and lookup for symbol names that should be excluded during ExtractAPI serialization.

Important symbols/configuration:
- `IgnoresFileNotFound` is a typed LLVM error carrying the missing path.
- `APIIgnoresList::create` builds an ignore list from multiple file paths using `FileManager`.
- Internal storage keeps both parsed `SymbolsToIgnore` and owning `MemoryBuffer`s so `StringRef`s remain valid.
- `shouldIgnore(StringRef SymbolName)` is the query surface.

Dependencies:
- Uses `clang::FileManager`, LLVM `Expected`/`ErrorInfo`, `MemoryBuffer`, and `SmallVector`.

Integration role:
- Consumed by `ExtractAPIActionBase` and `SymbolGraphSerializer` to suppress symbols without mutating the collected `APISet`.

Risks:
- Match key is symbol name, not USR, so collisions across scopes/modules are possible by design.
- Validity of `StringRef` entries depends on retaining the `Buffers` vector.

Study notes:
- This file is mostly API shape; parsing rules are only hinted at by “new line separated list”.

## `sources/llvm-project/clang/include/clang/ExtractAPI/APIRecords.inc`
Purpose: X-macro inventory of the `APIRecord` class hierarchy and the subset of record kinds that are also `RecordContext`s.

Important symbols/configuration:
- `CONCRETE_RECORD` and `ABSTRACT_RECORD` enumerate inheritance relationships and kind tags.
- `RECORD_CONTEXT` separately enumerates types that can contain child records.
- Included by other headers to generate visitor/casting boilerplate.

Dependencies:
- Coupled tightly to `API.h` record declarations and `RecordKind` enum values.

Integration role:
- Drives code generation patterns in `Serialization/APISetVisitor.h` and likely implementation files.
- Reduces duplication when adding new record kinds, but requires synchronized updates in multiple places.

Risks:
- Drift between this file and `API.h` is a structural failure mode.
- Macro-driven metaprogramming obscures compile errors when hierarchy changes are incomplete.

Study notes:
- Treat this as the authoritative registry for traversal/casting participation, not for payload definitions.

## `sources/llvm-project/clang/include/clang/ExtractAPI/DeclarationFragments.h`
Purpose: defines the tokenized declaration-fragment model used to describe symbol declarations in a syntax/semantics-aware way, plus builders for generating fragments from Clang AST nodes.

Important symbols/configuration:
- `DeclarationFragments::FragmentKind` tags syntax roles such as `Keyword`, `Identifier`, `TypeIdentifier`, `GenericParameter`, Objective-C parameter roles, and raw `Text`.
- `Fragment` stores spelling, kind, optional precise identifier, and optional `Decl*`.
- `append`/`insert` aggressively merge adjacent `Text` fragments to keep output compact.
- `AccessControl` is a small wrapper defaulting to `"public"`.
- `FunctionSignature` stores parameter names/fragments and return-type fragments.
- `DeclarationFragmentsBuilder` exposes a large static API for producing fragments for namespaces, variables, functions, tags, C++/ObjC declarations, templates, macros, typedefs, and subheadings.
- Templated `getFunctionSignature` shares logic across function-like declarations and special-cases function templates whose return type initially prints as `"type-parameter..."`.

Dependencies:
- Deeply tied to Clang AST type/decl APIs, `MacroInfo`, qualifiers, template arguments, and printing policies.

Integration role:
- Supplies structured declaration text for every `APIRecord` in `ExtractAPIVisitor`.
- Also provides access-control and signature metadata reused by serializers.

Risks:
- Text-fragment merging changes iterator/position expectations; callers using indices like `replace(..., Position)` must understand normalization.
- The template return-type spelling patch in `getFunctionSignature` is narrow and string-based.
- Many builders are declaration-kind specific; omissions or inconsistent formatting across kinds are easy to introduce.

Study notes:
- The fragment model is richer than plain pretty-printing: it is designed for downstream serialization/highlighting.
- Read this together with `API.h` fields `Declaration`, `SubHeading`, and `FunctionSignature`.

## `sources/llvm-project/clang/include/clang/ExtractAPI/ExtractAPIActionBase.h`
Purpose: shared frontend-action state and end-of-file logic for generating ExtractAPI output.

Important symbols/configuration:
- Owns `API` (`APISet`), output stream `OS`, `ProductName`, synthesized include `Buffer`, and `IgnoresList`.
- Declares `ImplEndSourceFileAction(CompilerInstance&)` as the common completion hook.

Dependencies:
- Connects frontend execution (`CompilerInstance`) with ExtractAPI collection and ignore-list filtering.

Integration role:
- Mixed into both `ExtractAPIAction` and `WrappingExtractAPIAction` so they share output generation infrastructure.

Risks:
- This header exposes only state shape; lifecycle correctness depends on derived actions calling the base helper at the right time.
- `Buffer` ownership implies generated synthetic source is part of the action contract.

Study notes:
- Small but important coordination layer between AST visitation and serialization.

## `sources/llvm-project/clang/include/clang/ExtractAPI/ExtractAPIVisitor.h`
Purpose: main AST-to-`APISet` collector. It uses `RecursiveASTVisitor` to walk Clang declarations and emits typed `APIRecord`s with declaration fragments, comments, hierarchy, and relationship metadata.

Important symbols/configuration:
- `impl::ExtractAPIVisitorBase<Derived>` contains most logic; public `ExtractAPIVisitor<>` supplies permissive defaults.
- Visit/walkup methods cover global vars/functions, enums, namespaces, records, C++ methods/templates/specializations, Objective-C containers/members, concepts, and typedefs.
- Filtering hooks: `shouldDeclBeIncluded(const Decl*)` and `fetchRawCommentForDecl(const Decl*)`.
- Helpers derive symbol hierarchy (`createHierarchyInformationForDecl`), module provenance (`getOwningModuleName`), base classes (`getBases`), anonymous-tag handling (`maybeMergeWithAnonymousTag`), and typedef naming for anonymous tags.

Dependencies:
- Heavy use of Clang AST, parent maps, module info, USR generation, availability, declaration-fragment builders, and `TypedefUnderlyingTypeResolver`.

Integration role:
- Populates `APISet` as the extraction phase between parsing and serialization.
- Encodes many policy choices: which declarations are skipped, how anonymous/embedded tags are represented, how properties/methods map to records, and how parent-child record chains are formed.

Risks:
- A lot of behavior is policy embedded in traversal code, especially skips for templates, locals, embedded declarations, and implicit methods.
- Anonymous-tag merging/removal is subtle: records may be created then removed or have child chains stolen into enclosing vars/fields/typedef-like representations.
- Parent hierarchy is USR-based and depends on previously created records; ordering assumptions matter.
- Some collection logic is asymmetrical: e.g. `recordObjCProperties` tracks `readonly` but the `Dynamic` bit is defined in `ObjCPropertyRecord` and not set here.

Study notes:
- This file is the best place to understand ExtractAPI semantics.
- The default `fetchRawCommentForDecl` falls back from embedded declarators to underlying tag comments, which explains how anonymous-tag typedef docs survive.

## `sources/llvm-project/clang/include/clang/ExtractAPI/FrontendActions.h`
Purpose: declares frontend actions that wire ExtractAPI collection into Clang compilation flows.

Important symbols/configuration:
- `ExtractAPIAction` derives from `ASTFrontendAction` and privately from `ExtractAPIActionBase`.
- It tracks `KnownInputFiles` and synthesizes a single include buffer in `PrepareToExecuteAction`, then emits results in `EndSourceFileAction`.
- `WrappingExtractAPIAction` derives from `WrapperFrontendAction` to run ExtractAPI alongside another action; it tracks `CreatedASTConsumer`.

Dependencies:
- Uses Clang frontend action APIs plus the shared base in `ExtractAPIActionBase.h`.

Integration role:
- `ExtractAPIAction` is the dedicated header-oriented entry point.
- `WrappingExtractAPIAction` is the side-effect mode for ordinary compilation jobs.

Risks:
- Comments note synthesized input replacement and dual end-of-file flows; lifecycle ordering bugs would be easy here.
- `WrappingExtractAPIAction` has explicit consumer-creation state, suggesting wrapper/action coordination is nontrivial.
- Several comments contain typos, but the more important point is that contract details are in comments, not visible implementation.

Study notes:
- Use this header to locate where ExtractAPI plugs into Clang frontend execution, but not to understand serialization details.

## `sources/llvm-project/clang/include/clang/ExtractAPI/Serialization/APISetVisitor.h`
Purpose: generic visitor/traversal framework for walking `APISet` records similarly to `RecursiveASTVisitor`.

Important symbols/configuration:
- `TRY_TO` macro provides short-circuit traversal.
- Three-tier pattern: `traverse*` for recursion, `walkUpFrom*` for base-chain visitation, `visit*` for per-class handling.
- X-macro inclusion of `APIRecords.inc` generates traversal and visitation methods for each record type.
- `traverseRecordContext` recurses through child chains, and `traverseAPIRecord` dispatches on `RecordKind`.

Dependencies:
- Depends on `API.h` and `APIRecords.inc`; mirrors the record hierarchy defined there.

Integration role:
- Base class for serializers like `SymbolGraphSerializer`.
- Centralizes consistent top-down visitor ordering across the rich `APIRecord` hierarchy.

Risks:
- Any mismatch between `RecordKind`, `APIRecords.inc`, and actual inheritance breaks dispatch.
- The generated traversal assumes every concrete record can be safely cast from `RecordKind`.

Study notes:
- This is infrastructure, not ExtractAPI policy.
- Understanding the walk-up order explains why derived serializers often only override `visit*`.

## `sources/llvm-project/clang/include/clang/ExtractAPI/Serialization/SymbolGraphSerializer.h`
Purpose: declares the serializer that converts an `APISet` into Symbol Graph Format JSON, including optional extension graphs for external modules.

Important symbols/configuration:
- `SymbolGraphSerializerOption` controls compactness and test labels.
- `ExtendedModule` groups `Symbols` and `Relationships` JSON arrays and provides mutation helpers.
- Serializer keeps `MainModule`, `ExtendedModules`, `Hierarchy`, ignore list, flags for testing/single-symbol mode, and `CurrentSymbol` bookkeeping.
- Relationship kinds are explicit: `MemberOf`, `InheritsFrom`, `ConformsTo`, `ExtensionTo`.
- Public entry points: `serializeMainSymbolGraph`, `serializeWithExtensionGraphs`, `serializeSingleSymbolSGF`.
- Overrides visitor methods for many record types to enrich JSON with kind-specific payload.

Dependencies:
- Builds on `APISetVisitor`, `API.h`, ignore lists, LLVM JSON types, string containers, version tuples, and output streams.

Integration role:
- Terminal stage of the ExtractAPI pipeline, turning collected semantic records into external interchange files.
- Handles module partitioning: symbols may emit into the main graph or into extension graphs keyed by external module name.

Risks:
- Serializer state is mutable across traversal (`CurrentSymbol`, `ModuleForCurrentSymbol`, `Hierarchy`), so reentrancy is not implied.
- Skip logic affects traversal itself to avoid serializing children of skipped parents; policy mistakes can silently drop subgraphs.
- Pointer returned from `ExtendedModule::addSymbol` is documented as unstable across insertions, so visit methods must be careful.
- External-module/category handling is policy-heavy and can change graph topology.

Study notes:
- Pair this with `APISetVisitor.h`: the serializer relies on visitor ordering to first build common record JSON then augment it in specialized `visit*` methods.
- The distinction between main vs extension graphs is a key architectural concern.

## `sources/llvm-project/clang/include/clang/ExtractAPI/TypedefUnderlyingTypeResolver.h`
Purpose: helper for resolving a typedef’s underlying type into declaration or symbol-reference form for ExtractAPI records.

Important symbols/configuration:
- `getUnderlyingTypeDecl(QualType)`
- `getSymbolReferenceForType(QualType, APISet&)`
- `getUSRForType(QualType)`
- Holds `ASTContext&` for type introspection.

Dependencies:
- Uses Clang AST typing APIs and the ExtractAPI `SymbolReference`/`APISet` model.

Integration role:
- Used by typedef visitation to populate `TypedefRecord::UnderlyingType`.

Risks:
- Type resolution policy is hidden in implementation; complex types, aliases, and dependent forms are likely edge cases.
- Returning both declaration and USR forms implies multiple resolution strategies must stay consistent.

Study notes:
- Narrow utility, but important for preserving semantic links from typedefs to underlying symbols instead of raw text only.
