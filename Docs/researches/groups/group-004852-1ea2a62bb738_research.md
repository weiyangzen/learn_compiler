## `sources/llvm-project/clang/lib/Basic/Sanitizers.cpp`
- Purpose: implements parsing, serialization, grouping, hashing, and weighted cutoff handling for sanitizer option sets declared in `Sanitizers.h` / `Sanitizers.def`.
- Important symbols: `SanitizerMaskCutoffs::set`, `operator[]`, `getAllScaled`; `parseSanitizerValue`; `parseSanitizerWeightedValue`; `serializeSanitizerSet`; `serializeSanitizerMaskCutoffs`; `expandSanitizerGroups`; `SanitizerMask::hash_value`; string converters for `llvm::AsanDtorKind` and `llvm::AsanDetectStackUseAfterReturnMode`.
- Configuration/data source: `clang/Basic/Sanitizers.def` is the single source of sanitizer names/groups and drives multiple switch/serialization tables via macros.
- Dependencies: LLVM `StringSwitch`, hashing, formatting, `raw_ostream`; C++ `std::optional`, `std::clamp`, `lround`.
- Integration role: frontend option parsing converts `-fsanitize=` style values into `SanitizerMask`; weighted values populate per-sanitizer cutoffs for later codegen/runtime plumbing.
- Risks: floating-point epsilon handling means values below `1e-9` are treated as absent; weighted parsing accepts only `[0,1]`; `serializeSanitizerMaskCutoffs` trims trailing `0` only, so formatting edge cases depend on `llvm::format("%.8f", ...)`.
- Study notes: group expansion is deliberately unconditional after parse because `AllowGroups` is already applied; the dense macro pattern is typical LLVM tablegen-lite code and worth tracing alongside `Sanitizers.def`.

## `sources/llvm-project/clang/lib/Basic/Sarif.cpp`
- Purpose: builds SARIF JSON output for diagnostics, including rules, artifacts, locations, code flows, and final document assembly.
- Important symbols: `SarifDocumentWriter::fileNameToURI`, `createPhysicalLocation`, `createRun`, `appendResult`, `endRun`, `createDocument`; helpers `percentEncodeURICharacter`, `adjustColumnPos`, `createTextRegion`, `resultLevelToStr`, `importanceToStr`.
- Configuration/data: emits SARIF with `columnKind = "unicodeCodePoints"` and fixed tool `informationUri`; `SchemaURI` / `SchemaVersion` come from the class declaration, not shown here.
- Dependencies: `SourceManager`/`SourceLocation` for file and region mapping; LLVM JSON, path utilities, UTF conversion helpers, `StringRef`, sorting.
- Integration role: bridges Clang diagnostics into SARIF-compliant JSON for external tooling, preserving file identity, ranges, thread/code flows, fingerprints, and rule metadata.
- Risks: many invariants are `assert`-guarded, so malformed ranges or invalid files fail hard in assertions; `adjustColumnPos` counts UTF-8 code points by raw buffer walking and assumes valid UTF-8 boundaries; artifact indexing is assigned by insertion order but flushed in sorted URI order.
- Study notes: `createPhysicalLocation` caches artifacts by URI, then `endRun` serializes rules/artifacts into the current run; URI generation handles UNC/Windows roots explicitly.

## `sources/llvm-project/clang/lib/Basic/SimpleTypoCorrection.cpp`
- Purpose: minimal typo-correction utility based on edit distance with early pruning.
- Important symbols: overloads of `SimpleTypoCorrection::add`, `getCorrectionIndex`, `getCorrection`, `hasCorrection`.
- Dependencies: `StringRef::edit_distance`, `IdentifierInfo`, `std::optional`.
- Integration role: likely used in parser/sema-style suggestion paths where a small candidate set is scanned and the best correction retained.
- Risks: pruning heuristic `Typo.size() / MinPossibleEditDistance < 3` is intentionally coarse and may skip plausible distant matches; tie behavior is first-match wins because only strictly smaller edit distances replace the best candidate.
- Study notes: `NextIndex` advances for every non-null candidate seen, so returned index is position in the scanned candidate stream, not a stable symbol identifier.

## `sources/llvm-project/clang/lib/Basic/SourceLocation.cpp`
- Purpose: implements printing, dumping, hashing, and `FullSourceLoc` forwarding utilities over `SourceManager`.
- Important symbols: `PrettyStackTraceLoc::print`; `SourceLocation::print`, `printToString`, `dump`; `SourceRange::print`, `printToString`, `dump`; `FullSourceLoc` accessors like `getExpansionLoc`, `getPresumedLoc`, `getLineNumber`, `getColumnNumber`, `isInSystemHeader`.
- Dependencies: `SourceManager`, `PrettyStackTrace`, LLVM `DenseMapInfo`, `FoldingSet`, `raw_ostream`.
- Integration role: core debugging/diagnostic support layer that turns compact source-location encodings into human-readable text and convenient high-level queries.
- Risks: behavior differs sharply for file vs macro IDs; printing macro locations recursively prints expansion plus spelling, so incorrect `SourceManager` state propagates into diagnostics.
- Study notes: `SourceLocation` and `SourceRange` are asserted trivially destructible because they live in unions; `PrintDifference` is optimized for compact range printing by omitting repeated filename/line context.

## `sources/llvm-project/clang/lib/Basic/SourceManager.cpp`
- Purpose: central implementation of Clang source location storage, file/buffer ownership, line tables, macro expansion mapping, ordering, and recovery behavior.
- Important symbols: `ContentCache::getBufferOrNone`; `LineTableInfo::{AddLineNote,FindNearestLineEntry}`; `SourceManager::{createFileIDImpl,createExpansionLocImpl,getFileIDLocal,getExpansionLocSlowCase,getSpellingLocSlowCase,getLineNumber,getColumnNumber,getPresumedLoc,isBeforeInTranslationUnit,computeMacroArgsCache,getMacroArgExpandedLocation,noteSLocAddressSpaceUsage}`; helper types `LineOffsetMapping`, `ExternalSLocEntrySource`, `SourceManagerForFile`.
- Configuration/state: maintains separate local vs loaded SLoc spaces, `NextLocalOffset` / `CurrentLoadedOffset`, caches for line lookups and macro args, overridden file tracking, and source-location usage statistics via LLVM `STATISTIC`.
- Dependencies: diagnostics, file manager, memory buffers, endian helpers, path-independent source abstractions, LLVM containers/allocators.
- Integration role: foundational service for lexing, preprocessing, parsing, diagnostics, modules/PCH loading, macro tracing, and source ordering across the entire frontend.
- Risks: many paths depend on delicate offset arithmetic and sentinel conventions (`FileID 0`, loaded IDs negative); overflow or invalid-source recovery is partially best-effort and partially fatal (`report_fatal_error` when expansion SLoc space is exhausted); numerous fast paths assume coherent cache state and valid UTF/file buffers.
- Study notes: three major themes are worth following separately: file/buffer lifecycle, expansion/file location transforms, and performance caches (`LastFileIDLookup`, line caches, TU-order cache). The fake-buffer recovery path is important for resilience when serialized or overridden content disappears.

## `sources/llvm-project/clang/lib/Basic/SourceMgrAdapter.cpp`
- Purpose: adapts LLVM `SourceMgr` diagnostics into Clang `SourceManager`/`DiagnosticsEngine`.
- Important symbols: `SourceMgrAdapter::mapLocation`, `mapRange`, `handleDiag`; static trampoline `handleDiag(const llvm::SMDiagnostic&, void*)`.
- Dependencies: LLVM `SourceMgr`, Clang diagnostics, `FixItHint`, `OptionalFileEntryRef`.
- Integration role: allows components producing LLVM-style textual diagnostics to report through Clang’s richer diagnostic pipeline with mapped locations, ranges, and fix-its.
- Risks: remarks are unimplemented and hit `llvm_unreachable`; default-file mapping is one-shot (`DefaultFile` cleared after first use); range translation uses `Diag.getColumnNo()` to reconstruct line-relative offsets, which assumes LLVM diagnostic column accounting matches the copied buffer.
- Study notes: buffer identity is keyed by `(llvm::SourceMgr*, BufferID)` so multiple source managers can coexist without collision.

## `sources/llvm-project/clang/lib/Basic/Stack.cpp`
- Purpose: tracks approximate thread-local stack usage and provides a slow path to rerun work on a fresh stack.
- Important symbols: `BottomOfStack`, `noteBottomOfStack`, `isStackNearlyExhausted`, `runWithSufficientStackSpaceSlow`.
- Configuration: uses `DesiredStackSize` from `Stack.h` and a fixed 256 KiB safety margin.
- Dependencies: LLVM `CrashRecoveryContext`, `ProgramStack`, thread-local storage.
- Integration role: low-level safety utility for recursive frontend operations that may otherwise overflow stack on deep inputs.
- Risks: heuristic depends on `llvm::getStackPointer()` semantics and a contiguous stack model; split-stack or unusual stack-growth models are only partially handled; if `BottomOfStack` is never initialized, checks silently do nothing.
- Study notes: the slow path preserves prior `BottomOfStack` around `RunSafelyOnNewStack`, which matters for nested or split-stack environments.

## `sources/llvm-project/clang/lib/Basic/StackExhaustionHandler.cpp`
- Purpose: emits a diagnostic once when stack space is nearly exhausted and wraps execution in the stack-safety helper.
- Important symbols: `StackExhaustionHandler::runWithSufficientStackSpace`, `warnOnStackNearlyExhausted`, `warnStackExhausted`.
- Dependencies: `Stack.h`, diagnostics ID `diag::warn_stack_exhausted`, `SourceLocation`.
- Integration role: higher-level frontend-facing policy layer above `Stack.cpp`, connecting stack checks to user-visible warnings.
- Risks: warning is intentionally one-shot per handler instance; behavior depends on the approximate `isStackNearlyExhausted` heuristic.
- Study notes: this file is very small because policy is separated from the stack mechanism itself.

## `sources/llvm-project/clang/lib/Basic/TargetDefines.h`
- Purpose: declares helper functions for defining target-specific preprocessor macros.
- Important symbols: `targets::DefineStd`, `defineCPUMacros`, `addCygMingDefines`.
- Dependencies: `LangOptions`, `MacroBuilder`, `StringRef`.
- Integration role: shared declaration layer used by target implementations and `Targets.cpp` support code.
- Risks: none visible here beyond normal declaration/definition coupling.
- Study notes: actual behavior is implemented in `Targets.cpp`; this header is a small internal utility interface, not a target model itself.

## `sources/llvm-project/clang/lib/Basic/TargetID.cpp`
- Purpose: parses, validates, canonicalizes, compares, and filename-sanitizes target IDs, currently with concrete support for AMDGPU feature-bearing IDs.
- Important symbols: `getAllPossibleTargetIDFeatures`, `getProcessorFromTargetID`, `parseTargetIDWithFormatCheckingOnly`, `parseTargetID`, `getCanonicalTargetID`, `getConflictTargetIDCombination`, `isCompatibleTargetID`, `sanitizeTargetIDInFileName`.
- Dependencies: LLVM triples, AMDGPU target parser, `StringMap`, `SmallSet`, `SmallVector`, `sys::path`.
- Integration role: supports offloading / multi-target workflows where target IDs encode processor plus per-target feature toggles such as `sramecc` and `xnack`.
- Risks: `getConflictTargetIDCombination` and `isCompatibleTargetID` dereference the result of `parseTargetIDWithFormatCheckingOnly` without checking for `nullopt`, so they assume prevalidated input; feature handling is target-specific and currently sparse outside AMDGPU.
- Study notes: canonicalization sorts features alphabetically and canonicalizes processor names first; unspecified feature values are treated as incompatible in `isCompatibleTargetID`, despite the comment describing an “All” default.

## `sources/llvm-project/clang/lib/Basic/TargetInfo.cpp`
- Purpose: implements the core target-ABI/data-layout model defaults and shared validation/parsing logic for inline asm constraints, language-option adjustments, and target properties.
- Important symbols: constructor `TargetInfo::TargetInfo`; `adjust`; `initFeatureMap`; `parseTargetAttr`; integer/float type query helpers; asm helpers `isValidGCCRegisterName`, `validateOutputConstraint`, `validateInputConstraint`, `simplifyConstraint`; OpenCL helpers; `Microsoft64BitMinGlobalAlign`.
- Configuration/state: establishes broad default ABI/type widths, alignments, address-space maps, C++ ABI, floating formats, fixed-point properties, allocator alignment assumptions, and feature maps before concrete targets override pieces.
- Dependencies: diagnostics, `LangOptions`, APFloat formats, target parser, address-space enums, inline-asm constraint infrastructure.
- Integration role: base class logic shared by every Clang target; concrete `TargetInfo` subclasses rely on these defaults and override only target-specific behavior.
- Risks: many APIs assume subclass overrides for target-specific semantics (`getDefaultCFBranchLabelScheme` fatally errors by default); `adjust` mutates target properties based on language flags, so consumers must call it in the correct phase; inline-asm validation is intentionally permissive/incremental in some paths and may reject unknown constraints rather than degrade gracefully.
- Study notes: separate the file mentally into three areas: ABI/type defaults, language-option adjustments, and inline-asm/register handling. The OpenCL/HLSL branches materially rewrite default C type layouts.

## `sources/llvm-project/clang/lib/Basic/Targets.cpp`
- Purpose: provides shared macro-definition helpers and the factory that maps a normalized LLVM triple plus target options to a concrete `TargetInfo` subclass.
- Important symbols: `targets::DefineStd`, `defineCPUMacros`, `addCygMingDefines`; `targets::AllocateTarget`; `TargetInfo::CreateTargetInfo`; `TargetInfo::validateOpenCLTarget`.
- Configuration/data: hard-coded architecture/OS/environment dispatch tree covering mainstream host targets, GPUs, SPIR/SPIR-V, WebAssembly, DirectX, OHOS/OpenHOS variants, and OS wrappers like `LinuxTargetInfo<T>`.
- Dependencies: many target subclass headers under `Targets/`, diagnostics, LLVM triple parsing, feature sorting/filtering.
- Integration role: this is the frontend’s target-construction entry point; it validates triple/CPU/tune/ABI/FP-math/features, initializes feature maps, applies target feature handling, and returns a fully configured `TargetInfo`.
- Risks: the factory is large and branchy, so missing triple cases or environment mismatches return `nullptr`; read-only feature filtering mutates `FeaturesAsWritten`; correctness depends on target subclasses implementing `setCPU`, `handleTargetFeatures`, `validateTarget`, and OpenCL hooks consistently.
- Study notes: `AllocateTarget` is architecture-first then OS/environment-specific; `CreateTargetInfo` is the higher-level orchestration layer that turns options into a validated target object after allocation.

## `sources/llvm-project/clang/lib/Basic/Targets.h`
- Purpose: thin internal umbrella header for target-construction support.
- Important symbols: includes `TargetDefines.h` and `clang/Basic/TargetInfo.h`.
- Dependencies: only those included headers.
- Integration role: gives target implementation files a single include for shared construction helpers and the `TargetInfo` base interface.
- Risks: none visible; purely organizational.
- Study notes: this file exists to decouple internal target-support sources from broader include churn rather than to add behavior itself.
