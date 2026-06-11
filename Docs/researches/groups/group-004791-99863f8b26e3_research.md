## `sources/llvm-project/clang/include/clang/Basic/DiagnosticSerialization.h`
- Purpose: thin public include for Clang serialization diagnostics; it exposes diagnostic IDs/messages for PCH/module/AST serialization code.
- Important symbols: includes `clang/Basic/Diagnostic.h` plus generated `DiagnosticSerializationInterface.inc`; this header itself declares nothing new.
- Dependencies/integration: relies on TableGen-generated interface from `DiagnosticSerializationKinds.td`; consumers include this to reference serialization diagnostic enums/constants without pulling in `.td` directly.
- Risks/study notes: behavior is defined almost entirely by generated content, so meaningful changes usually happen in the `.td` file or the codegen pipeline, not here.

## `sources/llvm-project/clang/include/clang/Basic/DiagnosticSerializationKinds.td`
- Purpose: TableGen source of diagnostics for AST/PCH/module deserialization and serialization workflows.
- Important symbols/configuration: `let Component = "Serialization"`; two categories are defined, `"AST Deserialization Issue"` and `"AST Serialization Issue"`. Diagnostics include fatal read/format/version mismatches, module relocation/import conflicts, ODR violations, config mismatches, VFS overlay mismatches, and serialization warnings like `warn_module_uses_date_time`.
- Dependencies: uses Clang diagnostic TableGen classes like `Error`, `Warning`, `Note`, `Remark`, `DefaultFatal`, `InGroup<DiagGroup<...>>`, `ShowInSystemHeader`, and `%select`/`%enum_select` formatting. Generated outputs feed headers like `DiagnosticSerializationInterface.inc`.
- Integration role: central schema for all user-facing diagnostics emitted by module/PCH readers and writers; also ties behavior to warning groups such as `module-file-config-mismatch`, `pch-vfs-diff`, and `decls-in-multiple-modules`.
- Risks: message text and placeholder order are ABI-like for tests and tooling that match exact diagnostics; changing severity/group/default handling can alter build outcomes. `%select` indices and phrasing must stay aligned with emitter call sites.
- Study notes: useful clusters are file validity/version checks, command-line/config consistency checks, module import/map relocation issues, and ODR diagnostics.

## `sources/llvm-project/clang/include/clang/Basic/DiagnosticTrap.h`
- Purpose: public include wrapper for trap diagnostics, analogous to other diagnostic component headers.
- Important symbols: includes `Diagnostic.h` and generated `DiagnosticTrapInterface.inc`.
- Dependencies/integration: generated content comes from `DiagnosticTrapKinds.td`; intended for codegen/sanitizer paths that build `TrapReason` metadata rather than terminal diagnostics.
- Risks/study notes: almost no logic here; any semantic change comes from the `.td` definitions or generator.

## `sources/llvm-project/clang/include/clang/Basic/DiagnosticTrapKinds.td`
- Purpose: defines trap-only diagnostics that are embedded into debug info for trap instructions, especially sanitizer trap modes.
- Important symbols/configuration: `let Component = "Trap"` and category `"Undefined Behavior Sanitizer"`. Currently visible definition is `trap_ubsan_arith_overflow`, using `%select` and `%enum_select<UBSanArithKind>` to encode signed/unsigned add/sub/mul overflow messages.
- Dependencies: depends on Trap diagnostic TableGen support and on an `UBSanArithKind` enum known to the formatter/generator.
- Integration role: bridges front-end/codegen trap sites to debugger-visible reason strings, distinct from normal `DiagnosticsEngine` consumers.
- Risks: formatter enum names must stay synchronized with the corresponding C++ enum; mismatch breaks generated formatting or causes incorrect trap messages.
- Study notes: this file shows a parallel diagnostic channel in Clang: structured trap metadata rather than user warnings/errors.

## `sources/llvm-project/clang/include/clang/Basic/DirectoryEntry.h`
- Purpose: declares `DirectoryEntry` and `DirectoryEntryRef`, Clang’s cached directory identity/reference layer used by `FileManager`.
- Important symbols: `DirectoryEntry` is an opaque friend-owned node; `DirectoryEntryRef` wraps a `StringMapEntry<ErrorOr<DirectoryEntry &>>`, preserves the accessed name via `getName()`, exposes canonical underlying identity via `getDirEntry()`, and supports pointer-like/dense-map use.
- Dependencies: depends on `CustomizableOptional`, LLVM `StringMap`, `DenseMapInfo`, hashing, `ErrorOr`; customized optional storage lives in `FileMgr::MapEntryOptionalStorage`.
- Integration role: separates “how the client spelled the path” from “which directory object it resolved to”, enabling caching, lookup identity, `OptionalDirectoryEntryRef`, and zero-overhead map-friendly storage.
- Risks: equality semantics are subtle. `isSameRef` compares the exact lookup entry/spelling, while hashing compares underlying `DirectoryEntry`; clients must choose intentionally. Special DenseMap keys and optional-none state are encoded in the pointer and must not leak into normal use.
- Study notes: this header is mostly about compact value semantics and container interoperability, not filesystem logic; actual population is in `FileManager`.

## `sources/llvm-project/clang/include/clang/Basic/ExceptionSpecificationType.h`
- Purpose: shared enum definitions and helpers for C++ exception specification state.
- Important symbols: `ExceptionSpecificationType` covers parsed, computed, unresolved, Microsoft-specific, and `noexcept` variants; helpers include `isDynamicExceptionSpec`, `isComputedNoexcept`, `isNoexceptExceptionSpec`, `isUnresolvedExceptionSpec`, and `isExplicitThrowExceptionSpec`. `CanThrowResult` plus `mergeCanThrow` model noexcept evaluation results.
- Dependencies: standalone except for the `clang` namespace.
- Integration role: common vocabulary between parser, semantic analysis, and AST/type logic when classifying function exception specs.
- Risks: helper predicates rely on enum ordering ranges (`>=`/`<=`), so inserting/reordering enum members can silently break logic.
- Study notes: `mergeCanThrow` depends on intentional enum ordering where “max” means “more throwable”.

## `sources/llvm-project/clang/include/clang/Basic/ExpressionTraits.h`
- Purpose: declares the enum for expression-trait intrinsics and APIs to map traits to internal names/spellings.
- Important symbols: `ExpressionTrait` is generated from `TokenKinds.def` via `EXPRESSION_TRAIT(...)`; `ET_Last` is computed by a second inclusion trick. Functions `getTraitName` and `getTraitSpelling` are declared `LLVM_READONLY`.
- Dependencies: requires `TokenKinds.def` to contain `EXPRESSION_TRAIT` entries and LLVM compiler attribute macros.
- Integration role: parser/semantic code can treat traits as compact enums while preserving user spelling and internal identifiers.
- Risks: the macro-inclusion pattern depends on `TokenKinds.def` structure; editing that file affects this enum shape. `ET_Last` is not a literal final enumerator name but a computed count sentinel.
- Study notes: this is a classic LLVM X-macro pattern; the actual trait set is elsewhere.

## `sources/llvm-project/clang/include/clang/Basic/FPOptions.def`
- Purpose: X-macro database describing packed floating-point option fields.
- Important symbols/configuration: each `FP_OPTION(name, type, width, previousName)` entry specifies storage width and predecessor ordering, e.g. `FPContractMode`, `ConstRoundingMode`, `SpecifiedExceptionMode`, `AllowFPReassociate`, `MathErrno`, `ComplexRange`.
- Dependencies: requires `FP_OPTION` to be defined by includers; references enum types on `LangOptions`.
- Integration role: likely used to generate compact FP option bit layouts, accessors, or serializers in a consistent order.
- Risks: bit widths are serialization/layout sensitive; changing widths, order, or predecessor links can break packed representations and compatibility with code expecting specific field ordering.
- Study notes: `previousName` suggests this database is used to compute bit offsets incrementally rather than just enumerate names.

## `sources/llvm-project/clang/include/clang/Basic/Features.def`
- Purpose: master X-macro database for `__has_feature` and `__has_extension` support.
- Important symbols/configuration: entries map feature names to predicates over `LangOpts` and `PP`; covers sanitizers, Objective-C, C/C++ language features, target capabilities, pointer authentication, HLSL/CUDA/HIP/OpenCL-related items, and Clang-specific extensions.
- Dependencies: includers must define `FEATURE` and/or `EXTENSION`; predicates assume `const LangOptions &LangOpts` and `const Preprocessor &PP` are in scope. Uses `SanitizerKind`, target triple checks, calling convention checks, etc.
- Integration role: central source of truth for front-end feature-query behavior exposed to user code; this directly affects preprocessor conditionals and compatibility surface.
- Risks: predicates are executable logic, not simple flags. Small edits can change source-compatibility behavior. Backward-compatibility notes in comments matter because many identifiers no longer strictly match “feature vs extension”.
- Study notes: useful to read in clusters: sanitizer exposure, language-standard gates, target/platform-specific features, then extension fallbacks for non-native modes.

## `sources/llvm-project/clang/include/clang/Basic/FileEntry.h`
- Purpose: declares `FileEntry`, `FileEntryRef`, and optional/container support for cached file identities in `FileManager`.
- Important symbols: `FileEntryRef` preserves accessed name plus underlying `FileEntry`; `MapValue` can store either a `FileEntry*` or redirect to another `MapEntry` for VFS external-name forwarding; accessors expose size, UID, modtime, unique ID, directory, special-file flags, and `closeFile()`. `FileEntry` stores real path, metadata, optional owned `vfs::File`, and cached `MemoryBuffer`.
- Dependencies: depends on `DirectoryEntryRef`, LLVM `PointerUnion`, `StringMap`, `UniqueID`, `MemoryBuffer`, and `CustomizableOptional`; optional and dense-map specializations mirror the directory design.
- Integration role: core bridge between logical filenames, VFS redirecting names, uniqued file identity, and cached file/buffer state. `updateFileEntryBufferSize` shows direct cooperation with z/OS encoding conversion logic.
- Risks: equality/hash use underlying `FileEntry`, while `isSameRef` uses lookup spelling; redirect chains in `getBaseMapEntry()` must remain acyclic and valid. Pointer-tagged special keys/optional-none state make misuse in raw pointer contexts dangerous.
- Study notes: this is one of the main “path spelling versus file identity” abstractions in Clang’s filesystem layer.

## `sources/llvm-project/clang/include/clang/Basic/FileManager.h`
- Purpose: declares Clang’s filesystem lookup/cache manager for real and virtual files/directories.
- Important symbols/configuration: caches include `UniqueRealDirs`, `UniqueRealFiles`, `SeenDirEntries`, `SeenFileEntries`, virtual entry vectors, bypass entries, canonical-name cache, stdin cache, stat-cache hook, and lookup statistics. Key APIs are `getDirectoryRef`, `getFileRef`, `getSTDIN`, `getVirtualFileRef`, `getBypassFile`, `getBufferForFile`, `getNoncachedStatValue`, path fixup/absolutization, canonical-name lookup, and stats export.
- Dependencies: built on LLVM VFS (`llvm::vfs::FileSystem`, `Status`, `File`), `FileEntry`/`DirectoryEntry`, `FileSystemOptions`, `FileSystemStatCache`, bump allocators, `Expected`, `ErrorOr`, and `UniqueID`.
- Integration role: central service used by preprocessor, source manager, module/PCH handling, and any path-based source acquisition. It normalizes relative paths via `WorkingDir`, uniques files by `UniqueID`, and mediates both real and virtual filesystem interactions.
- Risks: semantics are intentionally nuanced. `getFileRef` may return an external VFS name rather than the requested name; bypass files intentionally evade uniquing and can duplicate identities; canonical-name queries are flagged as expensive; cache-failure toggles affect negative caching behavior.
- Study notes: the internal model is three layers: real unique entries keyed by filesystem identity, seen-path caches keyed by spelling, and virtual/bypass overlays for special cases.

## `sources/llvm-project/clang/include/clang/Basic/FileSystemOptions.h`
- Purpose: minimal configuration object for filesystem behavior.
- Important symbols: single public field `WorkingDir`, used to resolve relative paths as if compilation happened under that directory.
- Dependencies: only `<string>`.
- Integration role: passed into `FileManager` and consulted by `fixupRelativePath`/`makeAbsolutePath`.
- Risks/study notes: tiny surface, but changes affect path resolution semantics across the whole front end.

## `sources/llvm-project/clang/include/clang/Basic/FileSystemStatCache.h`
- Purpose: declares a pluggable stat-cache interface for `FileManager`.
- Important symbols: abstract `FileSystemStatCache` with static dispatcher `get(...)` and virtual `getStat(...)`; concrete `MemorizeStatCalls` stores `llvm::StringMap<llvm::vfs::Status>` and overrides `getStat`.
- Dependencies: LLVM VFS/status/filesystem types, bump allocator, `StringMap`, `StringRef`.
- Integration role: used to reduce repeated filesystem `stat` traffic, especially for precompiled/pretokenized header workflows mentioned in comments.
- Risks: caching stale `Status` data can invalidate file-change detection assumptions if lifetime/invalidations are mishandled. The optional `vfs::File` output is intentionally awkward; implementers must respect ownership and file-vs-directory filtering.
- Study notes: this abstraction sits below `FileManager` lookup caches; it optimizes raw stat calls rather than high-level `FileEntry` objects.

## `sources/llvm-project/clang/include/clang/Basic/HLSLIntangibleTypes.def`
- Purpose: X-macro list of HLSL builtin “intangible” types, meaning types without a normal compile-time object/value representation.
- Important symbols/configuration: currently only `HLSL_INTANGIBLE_TYPE(__hlsl_resource_t, HLSLResource, HLSLResourceTy)`.
- Dependencies: includer must define `HLSL_INTANGIBLE_TYPE`; comments indicate mappings to `BuiltinType::Id` and `ASTContext` singleton IDs.
- Integration role: shared source for generating/declaring builtin HLSL type support in parser/AST/type systems.
- Risks/study notes: even a one-line table like this is schema-defining; adding entries expands builtin type space and requires all includers to handle them consistently.

## `sources/llvm-project/clang/include/clang/Basic/HLSLIntrinsics.td`
- Purpose: TableGen schema for HLSL intrinsic overload generation, documentation emission, and builtin alias/inline wrapper generation.
- Important symbols/configuration: foundational classes include `HLSLType`, `HLSLArgType`, `HLSLReturnType`, `VectorType`, `Varying`, `VaryingElemType`, `VaryingShape`, `ShaderModel`, `MatDim`, and `HLSLBuiltin`. Key codegen knobs are `Builtin`, `DetailFunc`, `Body`, `Args`, `ReturnType`, `ParamNames`, `IsConstexpr`, `IsConvergent`, varying type/shape expansion, and `Availability`.
- Dependencies: consumed by the `HLSLEmitter` backend to generate `hlsl_alias_intrinsics_gen.inc` and `hlsl_inline_intrinsics_gen.inc`; emitted APIs wrap Clang builtins like `__builtin_elementwise_*` and HLSL-specific builtins.
- Integration role: this file is effectively the declarative standard library surface for HLSL builtins in Clang. It encodes overload sets, shader-model gating, 16-bit availability rules, documentation comments, and whether an intrinsic lowers via alias, helper call, or literal inline body.
- Risks: it is easy to create inconsistent overload spaces. `VaryingTypes`, scalar/vector/matrix flags, and return-shape rules must agree or generated overloads become nonsensical. `Availability`, `Is16Bit`, and `IsConditionally16Bit` interact subtly with shader model 6.2 behavior. Inline `Body` strings are untyped snippets and bypass some structural checking.
- Study notes: read the file in layers: type system primitives, overload-generation helpers, then actual intrinsic definitions. The intrinsic section mixes pure aliases, detail-helper wrappers, and constexpr inline definitions, which indicates three distinct implementation strategies.

## `sources/llvm-project/clang/include/clang/Basic/HLSLRuntime.h`
- Purpose: HLSL runtime/environment helpers bridging LLVM triples and Clang HLSL concepts.
- Important symbols: `getStageFromEnvironment` maps `llvm::Triple::EnvironmentType` values to `ShaderStage` by arithmetic offset from `Triple::Pixel`; `isInitializedByPipeline` recognizes address spaces initialized by pipeline input. `ENUM_COMPARE_ASSERT` static assertions enforce enum correspondence.
- Dependencies: depends on `AddressSpaces.h`, `LangOptions.h`, `llvm::Triple`, and `ShaderStage`.
- Integration role: compile-time validation and utility mapping for HLSL target environments, likely used where target triple environment selects shader stage semantics.
- Risks: `getStageFromEnvironment` assumes LLVM and Clang enums stay numerically aligned and contiguous; the static asserts mitigate this, but the arithmetic mapping is intentionally brittle if either side changes shape.
- Study notes: the many `static_assert`s are the main point of this header; it is a guardrail against cross-project enum drift.

## `sources/llvm-project/clang/include/clang/Basic/HeaderInclude.h`
- Purpose: declares enums and string conversions for header-include reporting output modes.
- Important symbols: `HeaderIncludeFormatKind` (`None`, `Textual`, `JSON`) and `HeaderIncludeFilteringKind` (`None`, `Only_Direct_System`, `Direct_Per_File`). Conversion helpers map between enum values and CLI/user strings.
- Dependencies: LLVM `StringSwitch` and `llvm_unreachable`.
- Integration role: shared config vocabulary for tooling or frontend options that emit included-header information.
- Risks: `headerIncludeFormatKindToString` treats `HIFMT_None` as unreachable, unlike filtering where `none` is a valid printable state; callers must not stringify `HIFMT_None`. Parsing helpers silently default to “none”/false on unknown inputs.
- Study notes: this file is straightforward but encodes user-facing option spellings, so string changes are compatibility-sensitive.

## `sources/llvm-project/clang/include/clang/Basic/IdentifierTable.h`
- Purpose: declares Clang’s identifier intern table, per-identifier metadata (`IdentifierInfo`), Objective-C selector infrastructure, and related lookup/iteration abstractions.
- Important symbols: `TokenKey` bitmask flags model language/extension availability for keywords; `KeywordStatus` and `getKeywordStatus` classify them. `IdentifierInfo` packs token kind, builtin/ObjC/notable IDs, macro state, poisoning, AST deserialization flags, contextual keyword flags, and frontend token info into a tightly packed 64-bit-ish layout. `IdentifierTable` owns a `StringMap<IdentifierInfo*>` and optional external lookup. `Selector`, `MultiKeywordSelector`, and `SelectorTable` implement compact Objective-C selector uniquing.
- Dependencies: pulls in builtins, diagnostics, source locations, token kinds, LLVM `StringMap`, `FoldingSet`, pointer/tag utilities, allocators, and `Builtins.inc` / `TokenKinds.def` generated data. It is tightly coupled to `DeclarationName` storage conventions.
- Integration role: this is a core lexical/preprocessor/AST boundary type. Every identifier token points to `IdentifierInfo`; macro handling, keyword recognition, future-compat diagnostics, AST deserialization tracking, and Objective-C selector uniquing all depend on it.
- Risks: this file is dense with layout and encoding assumptions. Bitfield widths, `InterestingIdentifier` ordering, `IdentifierInfoAlignment`, and `Selector` pointer-tag encoding are all delicate. Comments explicitly warn that `Selector`/`DeclarationName` are tightly coupled; reordering union members or enum values can break opaque-pointer conversions. `RecomputeNeedsHandleIdentifier()` encodes a performance-critical approximation of preprocessor behavior and must stay aligned with `HandleIdentifier`.
- Study notes: useful subareas are: `IdentifierInfo` state machine for macros/keywords/poisoning, external lookup flow in `IdentifierTable::get`, reserved-identifier helpers, and Objective-C selector compaction. This header is foundational and performance-sensitive.

## `sources/llvm-project/clang/include/clang/Basic/JsonSupport.h`
- Purpose: inline helpers for formatting strings and source locations into JSON-ish output.
- Important symbols: `Indent`, `JsonFormat`, and `printSourceLocationAsJson`.
- Dependencies: `SourceManager`, `SourceLocation`, LLVM path utilities/raw streams, and string algorithms like `llvm::erase`.
- Integration role: utility layer for diagnostics/tools that want lightweight JSON emission without a full JSON library dependency.
- Risks: `JsonFormat` is manual escaping logic, not a general JSON serializer. It trims input, removes newlines entirely, and only escapes backslashes and double quotes; callers should not assume full JSON correctness for arbitrary Unicode/control characters. Returning `"null"` for empty input is semantic, not literal empty-string preservation.
- Study notes: `printSourceLocationAsJson` handles macro expansions by nesting expansion and spelling locations, which is the most semantically important behavior here.

## `sources/llvm-project/clang/include/clang/Basic/LLVM.h`
- Purpose: lightweight shared import header that forward-declares common LLVM types and re-exports them into namespace `clang`.
- Important symbols: forwards `StringRef`, `ArrayRef`, `SmallVector`, `Expected`, ref-counting classes, and stream types; also re-exports LLVM casting helpers (`isa`, `cast`, `dyn_cast`, etc.) into `clang`.
- Dependencies: deliberately minimal, but includes `llvm/Support/Casting.h` and `llvm/ADT/SmallVector.h` because they cannot be cleanly forward-declared / have compiler-workaround value.
- Integration role: ubiquitous convenience header reducing repeated namespace qualification and centralizing a small baseline of LLVM dependencies for Clang headers.
- Risks: comments explicitly warn against proliferating includes here; making it “heavier” has large transitive compile-cost impact across Clang.
- Study notes: this is infrastructure, not logic; its importance is in dependency hygiene.

## `sources/llvm-project/clang/include/clang/Basic/Lambda.h`
- Purpose: shared enums describing lambda capture defaults and capture kinds.
- Important symbols: `LambdaCaptureDefault` (`None`, `ByCopy`, `ByRef`) and `LambdaCaptureKind` (`This`, `StarThis`, `ByCopy`, `ByRef`, `VLAType`).
- Dependencies: standalone.
- Integration role: common parser/AST vocabulary for lambda introducer semantics.
- Risks/study notes: simple enum header, but downstream code may depend on explicit distinctions like `LCK_This` vs `LCK_StarThis` and the presence of `LCK_VLAType` for implementation-specific capture bookkeeping.

## `sources/llvm-project/clang/include/clang/Basic/LangOptions.def`
- Purpose: the master X-macro database for Clang language options and many target/front-end feature toggles.
- Important symbols/configuration: options are declared through `LANGOPT`, `ENUM_LANGOPT`, and `VALUE_LANGOPT`, carrying bit width, default, compatibility classification, and description. The visible set spans language standard modes, target/ABI modes, sanitization/FP behavior, modules/PCH, Objective-C/OpenCL/CUDA/HIP/HLSL/SYCL/OpenMP/OpenACC, visibility, lifetime safety, matrix types, pointer authentication, bounds safety, and numerous codegen-affecting knobs.
- Dependencies: includers must define the macros and provide referenced enum types such as `FPModeKind`, `HLSLLangStd`, `Visibility`, `ThreadModelKind`, and many others.
- Integration role: this is one of Clang’s primary declarative schemas. It likely drives `LangOptions` field generation, serialization, option plumbing, compatibility checking, and documentation/help text in generated or shared code.
- Risks: option widths and order are important for packed storage and serialization compatibility; the comments explicitly distinguish `Compatible`, `Benign`, and `NotCompatible`, which affects module/PCH validation behavior elsewhere. Changing defaults or classifications can silently alter cross-TU compatibility and feature-test results.
- Study notes: treat this as a data model, not just a list of flags. The most important dimensions are bit width/default value, compatibility class, and how options cluster into language mode, ABI/codegen, runtime/offload, and analysis/safety domains.
