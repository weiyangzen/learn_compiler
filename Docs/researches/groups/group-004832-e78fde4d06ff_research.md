## `sources/llvm-project/clang/lib/AST/ExprObjC.cpp`
- Purpose: implements Objective-C AST expression node behavior for literals, property references, message sends, and bridged casts declared in `ExprObjC.h`.
- Important symbols: `ObjCArrayLiteral::Create/CreateEmpty`, `ObjCDictionaryLiteral::Create/CreateEmpty`, `ObjCPropertyRefExpr::getReceiverType`, `ObjCMessageExpr` constructors plus `alloc`, `initArgsAndSelLocs`, `getCallReturnType`, `getReceiverRange`, `getSelector`, `children`, and `ObjCBridgedCastExpr::getBridgeKindName`.
- Storage/layout details: array and dictionary literals use `ASTContext::Allocate` plus trailing objects; `ObjCDictionaryLiteral` conditionally stores `ExpansionData` for pack expansions; `ObjCMessageExpr` stores either a selector or method pointer in `SelectorOrMethod` via `reinterpret_cast<uintptr_t>`.
- Dependencies: relies on `ASTContext` allocation, `computeDependence(this)` from `ComputeDependence.h`, `SelectorLocationsKind`, `TypeSourceInfo`, `ObjCMethodDecl`, and LLVM utilities like `llvm::copy` / `llvm_unreachable`.
- Integration role: these routines finalize AST node memory layout and semantic metadata after Sema builds Objective-C expressions; `getCallReturnType` bridges `instancetype` back to expression type, which matters to later type-dependent analysis and codegen.
- Risks: selector/method pointer punning is compact but brittle if invariants break; `Create` asserts selector locations for non-implicit messages; `children()` depends on receiver-kind-specific trailing layout; constant-initializer flags for empty literals are manually set in `CreateEmpty`.
- Study notes: pay attention to how non-standard selector locations are stored only when needed, and how receiver-kind switches drive source range, type, and child traversal behavior.

## `sources/llvm-project/clang/lib/AST/ExternalASTMerger.cpp`
- Purpose: implements `ExternalASTMerger`, which presents multiple external ASTs as one logical source of declarations and definitions.
- Important symbols: helper `Source<T>`, `Candidate`, `CanonicalizeDC`, `LookupSameContext`, `LazyASTImporter`, `ExternalASTMerger::ForEachMatchingDC`, `CompleteType`, `CanComplete`, `MaybeRecordOrigin`, `ForceRecordOrigin`, `FindExternalVisibleDeclsByName`, and `FindExternalLexicalDecls`.
- Core behavior: `LazyASTImporter` wraps `ASTImporter` with minimal import, reverse-name importing, origin tracking, and special delegation logic for temporary AST sources to avoid completing declarations from ephemeral contexts.
- Dependencies: built on `ASTImporter`, `ASTImporterSharedState`, `DeclContext` lookup, origin maps in `ExternalASTMerger`, and declaration subclasses such as `TagDecl`, `NamespaceDecl`, `ObjCContainerDecl`, and template decls.
- Integration role: this is the concrete bridge used when Clang needs lazy visible/lexical lookup or type completion across multiple ASTContext/FileManager pairs, keeping imported `DeclContext`s marked with external storage flags so later lookups re-enter the merger.
- Risks: lookup matching is heuristic when names are ambiguous; unsupported or multi-result context matches intentionally return null to force origin recording; many import errors are consumed rather than surfaced, which preserves progress but can hide failures; correctness depends heavily on `Origins` being maintained.
- Study notes: the temporary-source import shortcut is the most subtle path here; also note the explicit import of template specializations after importing a template declaration so lookup results become usable.

## `sources/llvm-project/clang/lib/AST/ExternalASTSource.cpp`
- Purpose: provides default no-op implementations for the `ExternalASTSource` interface.
- Important symbols: default implementations of `CompleteType`, `FindExternalVisibleDeclsByName`, `FindExternalLexicalDecls`, `LoadExternalSpecializations`, `layoutRecordType`, `GetExternalDecl`, and `incrementGeneration`.
- Dependencies: ties into `ASTContext`, `DeclarationName`, `ASTSourceDescriptor`, selector/decl deserialization hooks, and LLVM fatal error handling.
- Integration role: serves as the abstract baseline for real external AST providers; almost every method returns false/null/default so subclasses can override only the capabilities they support.
- Risks: if a subclass forgets to override a capability, behavior silently degrades to “nothing available”; `incrementGeneration` propagates to the top external source and fatally errors on counter overflow.
- Study notes: this file is mainly contract shape, but `incrementGeneration` is the only nontrivial shared mechanism and shows the intended chaining model for layered external sources.

## `sources/llvm-project/clang/lib/AST/FormatString.cpp`
- Purpose: implements shared parsing and type-checking support for `printf`/`scanf`-style format strings.
- Important symbols: parser helpers `ParseAmount`, `ParseNonPositionAmount`, `ParsePositionAmount`, `ParseFieldWidth`, `ParseArgPosition`, `ParseVectorModifier`, `ParseLengthModifier`, `ParseUTF8InvalidSpecifier`; semantic routines on `ArgType`, `OptionalAmount`, `LengthModifier`, `ConversionSpecifier`, and `FormatSpecifier`.
- Parsing/configuration details: behavior is conditioned by `LangOptions` (`OpenCL`, `ObjC`, `FixedPoint`, language mode) and `TargetInfo`/triple checks for platform-specific modifiers like `I32`, `I64`, `w`, GNU `a`, POSIX / FreeBSD / MSVCRT extensions, and Objective-C `%@`.
- Dependencies: depends on `FormatStringParsing.h`, `ASTContext` type queries, `TargetInfo`, UTF-8 helpers, Objective-C pointer types, block pointers, predefined sugar types, and Clang’s canonical/promotion rules.
- Integration role: centralizes the logic used by format-string analysis to parse specifiers, classify expected argument types, compare actual argument types, and validate target/language-specific modifier-specifier combinations.
- Risks: much behavior is extension-heavy and target-sensitive, so small changes can shift diagnostics across platforms; several matching paths intentionally allow promotions or pedantic mismatches; UTF-8 invalid-specifier recovery is narrow and only handles well-formed multibyte sequences.
- Study notes: the highest-value routines are `ArgType::matchesType`, `ArgType::matchesArgType`, and `FormatSpecifier::hasValidLengthModifier`, because they encode most diagnostics policy and ABI-sensitive compatibility rules.

## `sources/llvm-project/clang/lib/AST/FormatStringParsing.h`
- Purpose: declares the shared parsing API and a small utility template used by format-string parsers.
- Important symbols: `UpdateOnReturn<T>`, parser function declarations, and `SpecifierResult<T>`.
- Dependencies: includes `ASTContext`, `FormatString.h`, `Type.h`, and forward-declares `LangOptions`; the API is in `clang::analyze_format_string`.
- Integration role: this header is the boundary between concrete parsers and the reusable parsing helpers implemented in `FormatString.cpp`; `UpdateOnReturn` provides RAII pointer rollback/commit semantics for parsing cursors.
- Risks: `SpecifierResult::getValue()` has a non-const overload returning `const T &`, which is slightly unusual but still read-only; correctness of parser cursor updates depends on callers understanding `UpdateOnReturn` lifetime behavior.
- Study notes: the header is lightweight; the main thing to remember is that `SpecifierResult` models three states separately: stop, has parsed value, and empty/no-value.

## `sources/llvm-project/clang/lib/AST/HLSLResource.cpp`
- Purpose: implements helper methods for constructing embedded HLSL resource names.
- Important symbols: `EmbeddedResourceNameBuilder::pushBaseName`, `pushName`, `pushArrayIndex`, and `pushBaseNameHierarchy`.
- Dependencies: uses `llvm::StringRef`, `llvm::raw_svector_ostream`, `CXXRecordDecl`, and builder-owned state `Name` plus `Offsets`; assumes delimiter constants like `FieldDelim`, `BaseClassDelim`, and `ArrayIndexDelim` are defined in the corresponding header.
- Integration role: this is shared naming logic used during HLSL resource analysis in Sema/CodeGen, especially for nested fields, base-subobject paths, and array elements.
- Risks: `pushBaseNameHierarchy` hard-asserts single inheritance and successful base walking, reflecting an HLSL-specific structural assumption; offset tracking must stay consistent with appended delimiters for later consumers.
- Study notes: the file is small, but it encodes the canonical serialized naming scheme, so delimiter choices and offset pushes are the key details.

## `sources/llvm-project/clang/lib/AST/InferAlloc.cpp`
- Purpose: implements heuristics for inferring allocated object type and token metadata from allocation-related expressions.
- Important symbols: `typeContainsPointer`, `inferTypeFromSizeofExpr`, `inferPossibleTypeFromArithSizeofExpr`, `inferPossibleTypeFromVarInitSizeofExpr`, `inferPossibleTypeFromCastExpr`, `infer_alloc::inferPossibleType`, and `infer_alloc::getAllocTokenMetadata`.
- Heuristics/configuration: type inference first scans allocation-call arguments for `sizeof` patterns, including simple arithmetic and variable initializers, then falls back to a surrounding cast result type; metadata generation records a fully qualified canonical type name and whether the type recursively contains pointers.
- Dependencies: uses `ASTContext`, `Expr` subclasses (`UnaryExprOrTypeTraitExpr`, `BinaryOperator`, `DeclRefExpr`, `CallExpr`, `CastExpr`), record/base traversal, `PrintingPolicy`, and `llvm::AllocTokenMetadata`.
- Integration role: supports analyses or tooling that want richer information about allocator calls, likely for diagnostics or allocation instrumentation, without requiring full dataflow reasoning.
- Risks: the inference is explicitly heuristic and ignores later variable reassignment; `uintptr_t` is treated as pointer-like by name alone; incomplete record types cause `getAllocTokenMetadata` to return `nullopt` when no pointer was found, avoiding false negatives but leaving uncertainty unresolved.
- Study notes: distinguish the two outputs: `inferPossibleType` guesses the nominal allocated type from syntax, while `getAllocTokenMetadata` inspects a concrete `QualType` for pointer containment and stable naming.

## `sources/llvm-project/clang/lib/AST/InheritViz.cpp`
- Purpose: implements `CXXRecordDecl::viewInheritance`, which emits a Graphviz DOT graph for a class inheritance hierarchy and launches graph display.
- Important symbols: internal `InheritanceHierarchyWriter`, `WriteGraph`, `WriteNode`, `WriteNodeReference`, and `CXXRecordDecl::viewInheritance`.
- Dependencies: uses `ASTContext`, `CXXRecordDecl`, `QualTypeOrdering`, LLVM filesystem/temp-file helpers, `raw_fd_ostream`, DOT string escaping, and `DisplayGraph`.
- Integration role: this is a developer/debugging visualization aid rather than semantic infrastructure; it traverses base classes from a root record and encodes virtual vs non-virtual inheritance with unique node IDs and dashed edges.
- Risks: node identity for non-virtual bases depends on `DirectBaseCount`, so understanding repeated direct-base nodes requires the counter scheme; traversal assumes canonical `RecordType` access succeeds; external `dot`/viewer availability is implicit in `DisplayGraph`.
- Study notes: the interesting design choice is that virtual bases are deduplicated globally via `KnownVirtualBases`, while non-virtual bases can appear multiple times through separate direct-base counts.

## `sources/llvm-project/clang/lib/AST/ItaniumCXXABI.cpp`
- Purpose: provides AST-side support for the Itanium C++ ABI, including mangling numbering context behavior and basic ABI queries.
- Important symbols: `findAnonymousUnionVarDeclName`, `DecompositionDeclName`, `DenseMapInfo<DecompositionDeclName>`, `ItaniumNumberingContext`, `ItaniumSYCLNumberingContext`, `ItaniumCXXABI`, `CreateItaniumCXXABI`, and `createItaniumNumberingContext`.
- ABI/configuration details: `ItaniumCXXABI` computes member-pointer width/alignment from `ptrdiff_t`, doubles width for member-function pointers, uses `thiscall` only for non-variadic x86 Windows GNU methods, treats “nearly empty” as dynamic class with non-virtual size equal to one pointer, and leaves unnamed-tag bookkeeping / exception-copy constructor hooks as no-ops.
- Dependencies: relies on `CXXABI` base class, `MangleContext`, `ItaniumMangleContext`, `MangleNumberingContext`, `TargetInfo`, `ASTRecordLayout`, `BindingDecl`, `DecompositionDecl`, and LLVM dense map support.
- Integration role: this is the AST abstraction layer that codegen and name mangling query for Itanium-family ABI rules; numbering contexts are especially important for lambdas, blocks, static locals, anonymous unions, and structured bindings.
- Risks: decomposition-declaration numbering depends only on binding identifier sequences, so semantic equivalence assumptions are name-based here; several ABI hooks intentionally return null/do nothing, so unsupported features must be handled elsewhere; SYCL device numbering assumes lambdas are host-mangled first.
- Study notes: the most distinctive logic is in mangling-number assignment, especially lambda signature-based numbering and the SYCL override that preserves device-side stable numbering.
