## `sources/llvm-project/clang/include/clang/Basic/LangOptions.h`
- Central frontend configuration surface for language dialect, ABI, sanitizer, FP, module, Objective-C, offloading, visibility, and target-adjacent behavior. `LangOptionsBase` packs many booleans/enums into bitfields; `LangOptions` adds heap-backed state and helper queries.
- Important symbols:
  - Core enums such as `MSVtorDispMode`, `ShaderStage`, `PointerAuthenticationMode`, `ClangABI`, `CoreFoundationABI`, `FPModeKind`, `FPExceptionModeKind`, `ComplexRangeKind`, `GPUDefaultStreamKind`, `TranslationUnitKind`.
  - `LangOptionsBase::CompatibilityKind` documents which options affect AST/module compatibility.
  - Macro-driven storage/accessors via `LangOptions.def`; enum-valued options get generated getters/setters with bit-width assertions.
  - `FPOptions` and `FPOptionsOverride` compact floating-point mode state into integer storage using `FPOptions.def`.
  - `AtomicOptions` mirrors three atomic codegen booleans with enum-based access.
- Dependencies/configuration:
  - Pulls in ABI/runtime/visibility/sanitizer/target headers and LLVM types such as `Triple`, `RoundingMode`, `AllocTokenMode`, `dxbc::RootSignatureVersion`.
  - Depends on `LangOptions.def`, `FPOptions.def`, and `ABIVersions.def` for generated layout.
- Integration role:
  - Used by invocation parsing, parser, semantic analysis, AST/module compatibility checks, and CodeGen feature gating.
  - Helpers like `setLangDefaults`, `resetNonModularOptions`, `getOpenCLVersion*`, `getCLangStd`, and visibility/sign-return-address queries bridge command-line settings into semantic behavior.
- Risks:
  - Bitfield widths and enum values are ABI/serialization sensitive.
  - `ShaderStage` order is explicitly required to stay in sync with LLVM triple environment ordering.
  - Macro-generated fields hide the real storage layout; changes need coordinated updates across serialization and module compatibility logic.
- Study notes:
  - Read this together with `LangOptions.def`, `FPOptions.def`, and implementations of `setLangDefaults`/`resetNonModularOptions`.
  - The many boolean helper methods are the quickest map from raw options to semantic policy.

## `sources/llvm-project/clang/include/clang/Basic/LangStandard.h`
- Defines the frontend’s model of source language kinds and standardized dialects.
- Important symbols:
  - `enum class Language` distinguishes top-level inputs such as `C`, `CXX`, `OpenCL`, `CUDA`, `HIP`, `HLSL`, `LLVM_IR`, `CIR`.
  - `LangFeatures` is a bitmask describing capabilities (`C99`, `CPlusPlus20`, `GNUMode`, `OpenCL`, `HLSL`, etc.).
  - `struct LangStandard` stores `ShortName`, `Description`, `Flags`, `Language`, and optional numeric `Version`.
  - Query helpers such as `isC23()`, `isCPlusPlus20()`, `hasRawStringLiterals()`, `allowLiteralDigitSeparator()`.
- Dependencies/configuration:
  - `Kind` is generated from `LangStandards.def`.
  - Uses `llvm::Triple` in `getDefaultLanguageStandard`.
- Integration role:
  - Converts `-std=` names into semantic feature sets and default standard selection.
  - Supplies standardized version codes consumed elsewhere by `LangOptions`.
- Risks:
  - Feature checks are all derived from `Flags`; incorrect table entries in `.def` will silently skew parser/sema behavior.
  - `hasRawStringLiterals()` intentionally encodes a GNU C special case, so consumers should not assume it is “C++11 only”.
- Study notes:
  - This header is the API; the actual standard catalog is in `LangStandards.def`.

## `sources/llvm-project/clang/include/clang/Basic/LangStandards.def`
- X-macro data table enumerating all supported language standards, aliases, deprecated aliases, feature flags, and version codes.
- Important content:
  - `LANGSTANDARD(...)` rows for C, GNU C, C++, GNU C++, OpenCL, C++ for OpenCL, and HLSL dialects.
  - `LANGSTANDARD_ALIAS` and `LANGSTANDARD_ALIAS_DEPR` capture accepted spellings like `c++03`, `gnu2x`, `cl`, `CLC++2021`.
  - Draft standards use placeholder version codes such as `202400` for `c2y` and `c++2c`.
- Dependencies/configuration:
  - Requires caller-defined macros.
  - Feature expressions reference `LangFeatures` bits like `C23`, `GNUMode`, `HexFloat`.
- Integration role:
  - Drives enum generation, standard-name lookup, descriptions, and version/feature metadata without duplicating tables in C++.
- Risks:
  - Any reordering or renamed IDs changes generated enums.
  - Alias/deprecation handling is centralized here; parser diagnostics depend on this file being accurate.
- Study notes:
  - Compare this table against `LangStandard` helper methods to see how flags translate into language semantics.

## `sources/llvm-project/clang/include/clang/Basic/Linkage.h`
- Defines linkage and language-linkage enums plus small utility helpers used by AST and CodeGen.
- Important symbols:
  - `enum class Linkage`: `None`, `Internal`, `UniqueExternal`, `VisibleNone`, `Module`, `External`.
  - `LanguageLinkage` for C vs C++ linkage.
  - `GVALinkage` for CodeGen/AST-file-level global value linkage (`GVA_DiscardableODR`, `GVA_StrongODR`, etc.).
  - Helpers: `isExternallyVisible`, `getFormalLinkage`, `isExternalFormalLinkage`, `minLinkage`, `isDiscardableGVALinkage`, `isUniqueGVALinkage`.
- Dependencies/configuration:
  - Uses `llvm_unreachable`; otherwise self-contained.
- Integration role:
  - Encodes the semantic distinction between source-language linkage and CodeGen visibility/link-once behavior.
  - `minLinkage` is a merge helper when combining constraints from multiple declarations/contexts.
- Risks:
  - Helper correctness depends on enum ordering; `minLinkage` explicitly exploits that ordering with special handling for `VisibleNone`.
- Study notes:
  - `UniqueExternal` and `VisibleNone` are the non-obvious cases worth remembering because they split “formal linkage” from codegen visibility.

## `sources/llvm-project/clang/include/clang/Basic/MSP430Target.def`
- Generated X-macro database of MSP430 MCU names and optional hardware multiplier feature classification.
- Important content:
  - Default macro forms: `MSP430_MCU(NAME)` and `MSP430_MCU_FEAT(NAME, HWMULT)`.
  - Devices are grouped into plain MCUs, `16bit` multiplier MCUs, `32bit` multiplier MCUs, and a generic target `msp430i2xxgeneric`.
- Dependencies/configuration:
  - Generated from TI `devices.csv` by `Target/MSP430/gen-msp430-def.py`; comments explicitly say not to edit by hand.
- Integration role:
  - Lets target parsing / feature setup instantiate device-name tables or switch logic from a single source of truth.
- Risks:
  - Data-only file; risks are mostly generation drift or local manual edits getting out of sync with the generator.
- Study notes:
  - Consumers will define the macros differently to emit enums, lookup tables, or feature maps.

## `sources/llvm-project/clang/include/clang/Basic/MacroBuilder.h`
- Tiny utility for emitting preprocessor directives to a `raw_ostream`.
- Important symbols:
  - `MacroBuilder::defineMacro(Name, Value = "1", DeprecationMsg = "")`
  - `undefineMacro(Name)`
  - `append(Str)`
- Dependencies/configuration:
  - Uses `Twine` for cheap concatenation and `raw_ostream` as sink.
- Integration role:
  - Common helper for target predefined macros and generated preprocessor output.
  - Supports optional `#pragma clang deprecated(...)` emission when defining a deprecated macro.
- Risks:
  - No escaping/validation of names, values, or deprecation strings; caller must provide syntactically safe text.
- Study notes:
  - This is intentionally dumb text emission, not a structured PP API.

## `sources/llvm-project/clang/include/clang/Basic/MakeSupport.h`
- Declares a helper for GNU Make dependency-file escaping.
- Important symbols:
  - `quoteMakeTarget(StringRef Target, SmallVectorImpl<char> &Res)`.
- Dependencies/configuration:
  - Uses `StringRef` and mutable small-vector output.
- Integration role:
  - Feeds dependency file generation by quoting only Make-significant target characters.
- Risks:
  - Header comment states only `$`, `#`, space, and tab are quoted; consumers should not assume shell-style escaping.
- Study notes:
  - Implementation is not shown here; the contract is minimal and Make-specific.

## `sources/llvm-project/clang/include/clang/Basic/Module.h`
- Core data model for Clang modules, C++20 module units/fragments, and serialized PCM identity.
- Important symbols:
  - `ExternalSubmoduleSource` for lazy deserialization.
  - `ModuleFileKey` and `ModuleFileName` distinguish explicit, implicit, and in-memory module file identity/deduplication.
  - `ASTFileSignature` is a fixed 20-byte module-content hash wrapper.
  - `ModuleAttributes`, `ModuleRef`, `ModuleConstructorTag`.
  - `Module::ModuleKind` covers module-map modules, header units, interface/implementation units, partitions, and global/private fragments.
  - Rich state: submodules, headers, unresolved headers/exports/conflicts, imports, exports, direct uses, link libraries, config macros, visibility cache, top headers, AST file association.
  - `VisibleModuleSet` tracks import visibility and conflict callbacks with a generation counter.
- Dependencies/configuration:
  - Depends on filesystem abstractions (`FileEntryRef`, `DirectoryEntryRef`, `FileManager`), source locations, LLVM containers, and `LangOptions`/`TargetInfo` for availability checks.
  - Provides `DenseMapInfo<ModuleFileKey>` specialization for hashed storage.
- Integration role:
  - Central object shared by module map parsing, module loading, visibility checking, serialization, and C++20 module bookkeeping.
  - Distinguishes module-map semantics from named-module semantics in one type.
- Risks:
  - Large mutable state surface with caches (`VisibleModulesCache`) and unresolved/materialized dual references (`ModuleRef`).
  - Top-level AST file identity is stored only on the top-level module; callers must respect that invariant.
  - Many behaviors depend on subtle flags like `IsUnimportable`, `NoUndeclaredIncludes`, `ConfigMacrosExhaustive`, `NamedModuleHasInit`.
- Study notes:
  - Start with `ModuleKind`, `ModuleRef`, header storage, and visibility APIs; those explain most later behavior.
  - `ModuleFileName`’s “kind or suffix length” encoding is compact but easy to misread.

## `sources/llvm-project/clang/include/clang/Basic/NoSanitizeList.h`
- Wrapper around sanitizer special-case lists for selectively disabling or categorizing instrumentation.
- Important symbols:
  - `NoSanitizeList` holds `std::unique_ptr<SanitizerSpecialCaseList>` and `SourceManager &`.
  - Query APIs by entity kind: `containsGlobal`, `containsType`, `containsFunction`, `containsFile`, `containsMainFile`, `containsLocation`.
  - Internal helper `containsPrefix`.
- Dependencies/configuration:
  - Constructed from a vector of path strings originating from `LangOptions::NoSanitizeFiles`.
  - Depends on `SanitizerMask`, `SourceManager`, and `SourceLocation`.
- Integration role:
  - Frontend/codegen gating point for applying sanitizer ignorelists and categories.
- Risks:
  - Matching semantics are hidden in the underlying special-case list; this wrapper mainly routes entity types and source locations.
- Study notes:
  - Useful companion to the sanitizer-related fields in `LangOptions`.

## `sources/llvm-project/clang/include/clang/Basic/ObjCRuntime.h`
- Value object describing which Objective-C runtime family/version Clang is targeting and what behaviors that implies.
- Important symbols:
  - `ObjCRuntime::Kind`: `MacOSX`, `FragileMacOSX`, `iOS`, `WatchOS`, `GCC`, `GNUstep`, `ObjFW`.
  - Query methods for runtime capabilities: ARC support, native ARC/weak, retain/release entrypoints, alloc entrypoints, optimized setters, constant literals, subscripting, pointer arithmetic, terminate support, class stubs, direct dispatch, unwind exceptions, etc.
  - Parsing/stringification: `tryParse`, `getAsString`, stream insertion operator.
- Dependencies/configuration:
  - Uses `VersionTuple`, `Triple::ArchType`, hashing support, and `StringRef`.
- Integration role:
  - Converts a target runtime string/version into many semantic and CodeGen feature switches used throughout Objective-C handling.
- Risks:
  - Behavior is heavily table-driven by hard-coded version thresholds; subtle platform changes require careful updates.
  - Several methods note approximations or library/runtime mismatches, especially for GNU-family runtimes.
- Study notes:
  - This header is a policy table; read method-by-method rather than as one abstraction.

## `sources/llvm-project/clang/include/clang/Basic/OffloadArch.h`
- Enumerates offloading processor identifiers and helper classification APIs.
- Important symbols:
  - `enum class OffloadArch` spans NVIDIA `SM_*`, AMD `GFX*`, `AMDGCNSPIRV`, `Generic`, Intel CPU `GRANITERAPIDS`, Intel GPU `BMG_G21`, plus defaults `CudaDefault` and `HIPDefault`.
  - Helpers: `IsNVIDIAOffloadArch`, `IsAMDOffloadArch`, `IsIntelCPUOffloadArch`, `IsIntelGPUOffloadArch`, `IsIntelOffloadArch`.
  - Conversion APIs: `OffloadArchToString`, `OffloadArchToVirtualArchString`, `StringToOffloadArch`, `OffloadArchToTriple`.
- Dependencies/configuration:
  - Forward-declares LLVM `StringRef` and `Triple`.
- Integration role:
  - Shared architecture vocabulary for CUDA/HIP/OpenMP offloading option parsing and target triple selection.
- Risks:
  - Classification helpers rely on enum range ordering.
  - AIX name conflict required `SM_32_`, so consumers must not assume identifier spelling equals CLI spelling.
- Study notes:
  - The enum mixes real hardware and “generic/testing” entries; downstream handling likely treats them differently.

## `sources/llvm-project/clang/include/clang/Basic/OpenACCClauses.def`
- X-macro list of implemented OpenACC clauses plus aliases.
- Important content:
  - `VISIT_CLAUSE(...)` entries cover canonical clause names.
  - `CLAUSE_ALIAS(alias, canonical, deprecated)` captures spellings like `PCopy`, `PresentOrCopy`, `DType`.
- Dependencies/configuration:
  - Requires caller-defined `VISIT_CLAUSE`; optional `CLAUSE_ALIAS`.
- Integration role:
  - Single source for generating clause visitors, parsers, name tables, and alias metadata.
- Risks:
  - Alias deprecation status is data here; diagnostics and parser behavior will mirror this file.
- Study notes:
  - Compare directly with `OpenACCClauseKind` in `OpenACCKinds.h`; that header preserves aliases as separate enum values for diagnostics.

## `sources/llvm-project/clang/include/clang/Basic/OpenACCKinds.h`
- Defines OpenACC directive/clause/operator enums plus printing and classification helpers.
- Important symbols:
  - `OpenACCDirectiveKind`, with helpers `isOpenACCComputeDirectiveKind`, `isOpenACCCombinedDirectiveKind`, `isOpenACCDataDirectiveKind`.
  - `OpenACCAtomicKind`, `OpenACCClauseKind`, `OpenACCDefaultClauseKind`, `OpenACCReductionOperator`, `OpenACCGangKind`, `OpenACCModifierKind`.
  - Stream/diagnostic printers for all major enums.
  - `OpenACCModifierKind` is a bitmask enum with helper `isOpenACCModifierBitSet`.
- Dependencies/configuration:
  - Uses Clang diagnostics streaming support, LLVM bitmask utilities, and `llvm_unreachable`.
- Integration role:
  - Shared enum vocabulary for parser, diagnostics, and likely MLIR/OpenACC lowering boundaries.
  - Comments encode directive/clause applicability rules inline.
- Risks:
  - Clause enum includes alias spellings and a `Shortloop` placeholder that “shouldn’t be generated”; consumers must handle those carefully.
  - Printer switches must stay exhaustive with enum evolution.
- Study notes:
  - The comments on each clause are a compact semantic map of where the clause is permitted.

## `sources/llvm-project/clang/include/clang/Basic/OpenCLExtensionTypes.def`
- X-macro extension point for OpenCL builtin opaque extension types.
- Important content:
  - Base macro `EXT_OPAQUE_TYPE(Name, Id, Ext)`.
  - Helper macro `INTEL_SUBGROUP_AVC_TYPE` expands Intel AVC motion-estimation opaque types such as `intel_sub_group_avc_mce_payload_t`.
- Dependencies/configuration:
  - All listed types depend on the `cl_intel_device_side_avc_motion_estimation` extension string.
- Integration role:
  - Extends builtin type catalogs without hard-coding OpenCL extension types in multiple places.
- Risks:
  - Macro-contract file only; callers must define the right macro shape or nothing is emitted.
- Study notes:
  - These are opaque types, not normal scalar/vector builtin types.

## `sources/llvm-project/clang/include/clang/Basic/OpenCLExtensions.def`
- Master OpenCL extension/feature catalog with pragma requirements and version/core metadata.
- Important content:
  - Supports two inclusion styles: `OPENCLEXTNAME(ext)` or `OPENCL_GENERIC_EXTENSION(ext, pragma, avail, core, opt)`.
  - Encodes plain extensions, core features, and optional core features with minimum availability and version masks.
  - Covers Khronos, Clang-specific, AMD, Intel, and OpenCL C 3.0 feature macros such as `__opencl_c_*`.
- Dependencies/configuration:
  - Uses mask constants like `OCL_C_20`, `OCL_C_30`, `OCL_C_11P`; those come from `OpenCLOptions.h`.
- Integration role:
  - Feeds `OpenCLOptions` initialization and likely macro emission/diagnostic logic from a single table.
- Risks:
  - Table semantics are subtle: pragma-needed, available, core, and optional-core are independent dimensions.
  - Misclassification changes both feature availability and whether `#pragma OPENCL EXTENSION` matters.
- Study notes:
  - The comment explains the model well; core and optional core are intentionally distinct.

## `sources/llvm-project/clang/include/clang/Basic/OpenCLImageTypes.def`
- X-macro catalog of OpenCL image singleton types across read/write/read_write access modes.
- Important content:
  - Supports three inclusion styles: generic images, generic images with required extension, or full `IMAGE_TYPE(...)`.
  - Enumerates `image1d`, `image2d`, `image3d`, array/buffer/depth/MSAA variants.
  - MSAA variants are gated by `cl_khr_gl_msaa_sharing`.
- Dependencies/configuration:
  - Macro behavior changes based on whether the includer defines `GENERIC_IMAGE_TYPE`, `GENERIC_IMAGE_TYPE_EXT`, or `IMAGE_TYPE`.
- Integration role:
  - Central table for builtin type enumeration and access-qualified OpenCL image handling.
- Risks:
  - File emits many variants automatically; caller macro definitions must match the expected suffix/ID conventions.
- Study notes:
  - Access-qualified forms are generated systematically from one table, which is why the macro setup looks layered.

## `sources/llvm-project/clang/include/clang/Basic/OpenCLOptions.h`
- Implements the frontend’s OpenCL extension/feature support registry and version reasoning.
- Important symbols:
  - Anonymous-namespace version mask enum `OpenCLVersionID` plus `encodeOpenCLVersion` and `isOpenCLVersionContainedInMask`.
  - `OpenCLOptions::OpenCLOptionInfo` stores `WithPragma`, `Avail`, `Core`, `Opt`, `Supported`, `Enabled` and helpers `isCoreIn`, `isOptionalCoreIn`, `isAvailableIn`.
  - Query APIs: `isKnown`, `isAvailableOption`, `isSupported*`, `isWithPragma`, `enable`, `support`, `acceptsPragma`, `disableAll`.
  - Target/diagnostic hooks: `addSupport`, `diagnoseUnsupportedFeatureDependencies`, `diagnoseFeatureExtensionDifferences`.
- Dependencies/configuration:
  - Includes `LangOptions.h`; uses `llvm::StringMap`.
  - Semantics are driven by data from `OpenCLExtensions.def`.
- Integration role:
  - Central gate for whether an OpenCL feature exists, is target-supported, is core, or merely pragma-enabled in the active language version.
  - `areProgramScopeVariablesSupported()` shows how higher-level semantic rules are expressed on top of option availability.
- Risks:
  - Distinguishes “supported” from “enabled”; consumers must choose the right query.
  - Anonymous-namespace helpers in a header mean each translation unit gets its own internal copies.
- Study notes:
  - Read this alongside `LangOptions::getOpenCLCompatibleVersion()` and `OpenCLExtensions.def`.

## `sources/llvm-project/clang/include/clang/Basic/OpenMPKinds.def`
- X-macro data list for OpenMP clause sub-kinds, modifiers, and related taxonomies.
- Important content:
  - Enumerates schedule kinds/modifiers, depend kinds, map kinds/modifiers, default/defaultmap categories, device types/modifiers, order/reduction/bind kinds, and newer 6.0/6.1 items.
  - Includes OpenACC-interoperability extension `ompx_hold`.
- Dependencies/configuration:
  - Each category is emitted only if the includer defines the corresponding macro.
- Integration role:
  - Shared table for generating enums and name maps in OpenMP support code without duplicating lists.
- Risks:
  - Category ordering feeds generated enum values in `OpenMPKinds.h`.
- Study notes:
  - This file carries specification-version growth directly; note the explicitly labeled OpenMP 6.0 and 6.1 additions.

## `sources/llvm-project/clang/include/clang/Basic/OpenMPKinds.h`
- Frontend-facing OpenMP enum/type layer built partly on LLVM’s `OMPConstants`.
- Important symbols:
  - `using OpenMPDirectiveKind = llvm::omp::Directive;`
  - `using OpenMPClauseKind = llvm::omp::Clause;`
  - Many local enums generated from `OpenMPKinds.def`: schedule/depend/map/defaultmap/device/order/reduction/bind/allocate/threadset/etc.
  - Small helper structs: `OpenMPScheduleTy`, `OMPInteropInfo`.
  - Rich classification/query API for directives and clauses: loop/worksharing/tasking/parallel/target/teams/simd/distribute/transformation/capturing/executable/informational/nesting checks.
- Dependencies/configuration:
  - Depends on `LangOptions`, LLVM sequence/string support, and `llvm/Frontend/OpenMP/OMPConstants.h`.
  - `llvm::enum_iteration_traits` is specialized for `OpenMPDefaultmapClauseKind`.
- Integration role:
  - Shared semantic vocabulary and helper predicates for parser, sema, CodeGen, and diagnostics.
- Risks:
  - Mixes LLVM-owned directive/clause enums with Clang-owned subkind enums; updates require coordination across projects.
  - Many helper predicates encode spec logic; subtle mistakes here can affect large swaths of OpenMP handling.
- Study notes:
  - Treat this as the semantic index of OpenMP support; the declaration list hints at the major directive families Clang cares about.

## `sources/llvm-project/clang/include/clang/Basic/OperatorKinds.def`
- X-macro database of overloadable C++ operators and their properties.
- Important content:
  - `OVERLOADED_OPERATOR` entries encode spelling, token name, unary/binary legality, and member-only restriction.
  - `OVERLOADED_OPERATOR_MULTI` covers multi-token spellings like `new[]`, `delete[]`, `()`, `[]`, `?`.
  - Includes `co_await` with token `kw_co_await`.
- Dependencies/configuration:
  - Caller supplies the macros; default multi-token form falls back to token `unknown`.
- Integration role:
  - Drives generation of operator enums/tables used in parsing and overload resolution.
- Risks:
  - Property bits are semantic: wrong unary/binary/member-only flags would corrupt overload validation.
  - `Conditional` is included even though `?:` is not overloadable, because overload-resolution machinery still needs it.
- Study notes:
  - The file comment is unusually good and explains each macro parameter.

## `sources/llvm-project/clang/include/clang/Basic/OperatorKinds.h`
- Public enum/API wrapper around `OperatorKinds.def`.
- Important symbols:
  - `enum OverloadedOperatorKind` with `OO_None`, `OO_*`, `NUM_OVERLOADED_OPERATORS`.
  - `getOperatorSpelling`.
  - `getRewrittenOverloadedOperator` for rewrite relations such as `<`/`<=`/`>`/`>=` to `<=>`, and `!=` to `==`.
  - `isCompoundAssignmentOperator`.
- Dependencies/configuration:
  - Enum values come directly from `OperatorKinds.def`.
- Integration role:
  - Shared representation for parser, sema, and overload resolution.
- Risks:
  - `isCompoundAssignmentOperator` depends on contiguous enum ordering from `OO_PlusEqual` to `OO_PipeEqual`.
- Study notes:
  - The rewrite helper is a concise hint at C++20 comparison rewriting support.

## `sources/llvm-project/clang/include/clang/Basic/OperatorPrecedence.h`
- Declares precedence levels for expression parsing and a token-to-precedence query.
- Important symbols:
  - `namespace prec { enum Level { Unknown, Comma, Assignment, ... PointerToMember }; }`
  - `getBinOpPrecedence(tok::TokenKind Kind, bool GreaterThanIsOperator, bool CPlusPlus11)`.
- Dependencies/configuration:
  - Depends on `TokenKinds.h`.
  - `GreaterThanIsOperator` and `CPlusPlus11` parameters indicate precedence can depend on parsing context/language mode.
- Integration role:
  - Parser utility for precedence climbing / expression parsing.
- Risks:
  - Context-sensitive `>` handling matters around templates.
- Study notes:
  - This file is intentionally minimal; actual precedence policy lives in the implementation.

## `sources/llvm-project/clang/include/clang/Basic/OptionalUnsigned.h`
- Small zero-cost optional wrapper specialized for unsigned-like values and enums by storing `value + 1`.
- Important symbols:
  - Template `OptionalUnsigned<T>` with `underlying_type`, `has_value`, `operator*`, `value_or`, comparisons, and internal-representation conversion.
  - Alias `UnsignedOrNone`.
- Dependencies/configuration:
  - Requires unsigned underlying type; supports enums via `std::underlying_type`.
  - Uses `llvm::type_identity` compatibility shim.
- Integration role:
  - Compact optional index/enum representation where `0` can serve as “none”.
- Risks:
  - Only valid for unsigned domains; passing signed types is rejected by `static_assert`.
  - Raw internal representation is exposed, so serialization callers must preserve the +1 convention.
- Study notes:
  - This is a specialized alternative to `std::optional<unsigned>` aimed at tighter storage.

## `sources/llvm-project/clang/include/clang/Basic/PPCTypes.def`
- X-macro list of PowerPC-specific vector/MMA/VSX builtin types.
- Important content:
  - Supports `PPC_VECTOR_TYPE`, `PPC_VECTOR_MMA_TYPE`, and `PPC_VECTOR_VSX_TYPE`.
  - Listed types: `__dmr2048`, `__dmr1024`, `__vector_quad`, `__vector_pair`.
- Dependencies/configuration:
  - Macro fallbacks let includers request all types, only MMA types, or only VSX types.
- Integration role:
  - Centralizes PPC builtin type definitions for type system/codegen tables.
- Risks:
  - Data-only macro file; consumer macro choices determine what subsets get emitted.
- Study notes:
  - Type sizes are explicit in bits and likely feed builtin type metadata.

## `sources/llvm-project/clang/include/clang/Basic/ParsedAttrInfo.h`
- Defines the plugin-extensible metadata/API for parsed attributes.
- Important symbols:
  - `ParsedAttrInfo` bitfields capture attribute kind, arg counts, parsing behavior, target specificity, applicability to type/stmt, GCC familiarity, pragma-attribute support.
  - `Spelling` array records syntax plus normalized full name.
  - Virtual hooks for applicability checks, mutual exclusion, language/target gating, spelling remapping, pragma match rules, and actual handling on decls/statements.
  - Static lookup APIs: `get`, `getAllBuiltin`.
  - Plugin registry: `ParsedAttrInfoRegistry`, `getAttributePluginInstances`.
- Dependencies/configuration:
  - Depends on attribute-common metadata, sema declarations, LLVM registry, and subject-match rules.
- Integration role:
  - Bridge between declarative/builtin attribute knowledge and plugin-defined custom attributes.
  - Central extension point for `#pragma clang attribute` matching and attribute semantic application.
- Risks:
  - Many fields are small bitfields; counts are capped by field width.
  - Default virtual methods mostly return permissive values, so plugin authors must override carefully.
- Study notes:
  - This is the contract plugins derive from, not the parser implementation itself.

## `sources/llvm-project/clang/include/clang/Basic/PartialDiagnostic.h`
- Lightweight, copyable/movable “diagnostic closure” that stores a diagnostic ID plus deferred arguments/ranges/fix-its.
- Important symbols:
  - `PartialDiagnostic` inherits `StreamingDiagnostic`.
  - Constructors from ID+allocator and from `Diagnostic`.
  - `operator<<` forwards deferred arguments into storage.
  - `Emit`, `EmitToString`, `Reset`, `swap`, `getDiagID`, `getStringArg`.
  - `using PartialDiagnosticAt = std::pair<SourceLocation, PartialDiagnostic>`.
- Dependencies/configuration:
  - Depends on `Diagnostic`, `DiagnosticBuilder`, `SourceLocation`, and `DiagStorageAllocator`.
- Integration role:
  - Lets Sema and other layers store or forward diagnostics before attaching them to an actual emission site.
- Risks:
  - Comment explicitly notes Sema assumes location-invariant, memcpy-safe behavior.
  - Storage ownership is subtle across copy/move constructors and custom storage constructor.
- Study notes:
  - `EmitToString` is useful for understanding formatting flow: report, stream args, format, clear builder.

## `sources/llvm-project/clang/include/clang/Basic/PlistSupport.h`
- Inline helpers for emitting plist/XML diagnostics or analysis data with file/location bookkeeping.
- Important symbols:
  - `markup::FIDMap`, `AddFID`, `GetFID`.
  - XML writers: `Indent`, `EmitPlistHeader`, `EmitInteger`, `EmitString`, `EmitLocation`, `EmitRange`.
- Dependencies/configuration:
  - Uses `SourceManager`, `SourceLocation`, `CharSourceRange`, `raw_ostream`, and LLVM containers.
- Integration role:
  - Shared serialization utility for plist-style outputs, including stable file-ID indexing.
- Risks:
  - `EmitRange` requires `CharSourceRange` and asserts against token ranges.
  - Range end intentionally preserves an old off-by-one behavior for backward compatibility.
- Study notes:
  - `EmitString` performs manual XML escaping; this header is pure emission glue, not a generic plist library.
