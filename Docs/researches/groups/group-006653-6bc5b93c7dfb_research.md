## `sources/llvm-project/llvm/lib/Transforms/IPO/StripSymbols.cpp`

Purpose: implements several IPO passes that strip symbol names, debug intrinsics/metadata, and dead call-graph profile metadata from an LLVM `Module`. It is destructive by design: readability and some metadata-driven tooling are intentionally reduced to mimic `strip`-style postprocessing.

Important symbols/configuration:
- `StripGlobalConstants`: hidden CLI flag controlling whether dead debug compile units referencing constant globals are removed aggressively.
- `OnlyUsedBy`, `RemoveDeadConstant`: local dead-constant cleanup helpers used after deleting debug intrinsics.
- `StripSymtab`, `StripTypeNames`, `StripSymbolNames`: remove local/global value names and named struct type names, optionally preserving `llvm.dbg*`.
- `findUsedValues`: preserves symbols referenced by `llvm.used` / `llvm.compiler.used`.
- `stripDebugDeclareImpl`: erases `llvm.dbg.declare` calls and recursively deletes now-dead constant/instruction operands.
- `stripDeadDebugInfoImpl`: recomputes live `DIGlobalVariableExpression` and `DICompileUnit` sets, rewrites `llvm.dbg.cu`, and drops dead debug globals/CUs.
- Pass entrypoints: `StripSymbolsPass`, `StripNonDebugSymbolsPass`, `StripDebugDeclarePass`, `StripDeadDebugInfoPass`, `StripDeadCGProfilePass`.

Dependencies/integration:
- Uses LLVM IR/debug metadata APIs (`DebugInfoFinder`, `NamedMDNode`, `Module::getModuleFlag`, `Intrinsic::getDeclarationIfExists`) and local cleanup utilities (`RecursivelyDeleteTriviallyDeadInstructions`).
- Preserves only `CFGAnalyses` for most passes; `StripDeadCGProfilePass` returns `none()` when it mutates module flags.

Risks:
- Name stripping intentionally breaks human readability and may impact consumers that depend on internal symbol/type names.
- `RemoveDeadConstant` only destroys certain constant kinds and skips non-local globals/functions; incomplete cleanup is possible by design.
- Debug cleanup depends on current metadata graph shape; subtle DI evolution can change liveness behavior.
- `StripDeadCGProfilePass` only filters null-containing edges from `"CG Profile"` metadata; malformed but non-null entries survive.

Study notes:
- Good file for understanding LLVM’s split between IR symbol tables, type names, intrinsics, and named metadata.
- The `llvm.used` preservation path is the main guard against stripping symbols that still matter for linkage/tooling.
- `stripDeadDebugInfoImpl` is conservative: it rebuilds liveness from functions/instructions rather than trusting older CU/global lists.

## `sources/llvm-project/llvm/lib/Transforms/IPO/ThinLTOBitcodeWriter.cpp`

Purpose: writes ThinLTO bitcode, optionally splitting a module into a regular-LTO “merged” part and a ThinLTO part when type metadata / CFI / WPD constraints require it. It also promotes internal symbols/type IDs so cross-module ThinLTO consumers can reference them safely.

Important symbols/configuration:
- `allowPromotionAlias`: limits inline-asm promotion aliases to conservative symbol characters.
- `promoteInternals`: renames local-linkage globals/functions with `ModuleId`, promotes to external+hidden, updates matching import-side values, and rewrites matching comdats.
- `promoteTypeIds`: externalizes distinct type metadata IDs used by `type_test`, `public_type_test`, `type_checked_load*`, and `MD_type`.
- `simplifyExternals`: drops unused declarations and canonicalizes external function declarations to `void()` unless intrinsic/already-empty.
- `filterModule`: keeps only definitions selected by a predicate, otherwise converts to declarations or erases.
- `cloneUsedGlobalVariables`: copies `llvm.used` / `llvm.compiler.used` membership into cloned modules.
- `mustEmitToMergedModule`: currently special-cases `__cfi_check`.
- `splitAndWriteThinLTOBitcode`: main split path; clones merged module, strips debug info, builds CFI metadata (`cfi.functions`, `aliases`, `symvers`), simplifies externals, builds summary indexes, and writes multi-module bitcode.
- `enableSplitLTOUnit`, `requiresSplit`, `writeThinLTOBitcode`: dispatch between unsplit and split output modes.
- `ThinLTOBitcodeWriterPass::run`: pass-manager entrypoint using `AAManager` and `ModuleSummaryIndexAnalysis`.

Dependencies/integration:
- Tied to ThinLTO summary/index infrastructure (`buildModuleSummaryIndex`, `writeThinLinkBitcodeToFile`), cloning, alias analysis, type metadata utilities, and module symbol table support for asm symvers.
- Integrates closely with Whole Program Devirtualization/CFI: `MD_type`, `MD_associated`, eligible virtual functions, `__cfi_check`, `cfi.functions` named metadata.
- Emits both full backend-consumed bitcode and optional minimized thin-link bitcode, reusing the full-module hash.

Risks:
- Mutates the original module `M` in-place during splitting/promotion; callers must treat the module as transformed after writing.
- Comdat renaming and alias promotion are correctness-sensitive, especially for COFF/asm references.
- `simplifyExternals` intentionally discards detailed function types on declarations; downstream code must rely on call-site casts.
- Split decisions hinge on metadata presence and module IDs; missing `ModuleId` forces fallback to unsplit regular-LTO emission.

Study notes:
- The split model is “keep type-metadata-sensitive objects in merged/full-LTO, leave importable bodies in thin module”.
- `promoteTypeIds` must run before cloning because distinct metadata nodes would diverge across clones.
- The file is a useful map of how LLVM serializes hybrid Regular/ThinLTO state into one bitcode container.

## `sources/llvm-project/llvm/lib/Transforms/IPO/WholeProgramDevirt.cpp`

Purpose: implements whole-program devirtualization across regular LTO, ThinLTO export/import, hybrid split-LTO, and speculative non-LTO mode. It optimizes virtual calls using type metadata and summaries, supporting direct-call devirtualization, virtual constant propagation, uniform/unique return-value folding, and x86_64 branch funnels.

Important symbols/configuration:
- CLI controls: `ClSummaryAction`, `ClReadSummary`, `ClWriteSummary`, `ClDevirtualizeSpeculatively`, `ClThreshold`, `WholeProgramVisibility`, `DisableWholeProgramVisibility`, `SkipFunctionNames`, `WholeProgramDevirtKeepUnreachableFunction`, `DevirtCheckMode`.
- Statistics/debugging: `STATISTIC` counters, `DEBUG_COUNTER(CallsToDevirt)`.
- Data structures:
  - `PatternList`: glob-based skip list.
  - `VTableSlot` / `VTableSlotSummary`: `(typeid, byte offset)` keys for a virtual function slot.
  - `VirtualCallSite`, `CallSiteInfo`, `VTableSlotInfo`: group IR and summary callsites, including constant-argument partitions.
  - `DevirtModule`: IR-level engine for regular LTO / import / testing / speculative mode.
  - `DevirtIndex`: summary-only ThinLTO export engine.
- Core helpers:
  - `findLowestOffset`, `setBeforeReturnValues`, `setAfterReturnValues`, `rebuildGlobal`: allocate and materialize storage before/after vtables for virtual constant propagation.
  - `buildTypeIdentifierMap`, `scanTypeTestUsers`, `scanTypeCheckedLoadUsers`: discover devirtualizable callsites from `llvm.type.test`, `llvm.public.type.test`, and `llvm.type.checked.load[_relative]`.
  - `tryFindVirtualCallTargets`: resolve candidate callees from vtable metadata or summary vtable function tables.
  - `trySingleImplDevirt`, `applySingleImplDevirt`: direct-call rewrite when all targets collapse to one implementation.
  - `tryVirtualConstProp`, `tryUniformRetValOpt`, `tryUniqueRetValOpt`, `applyVirtualConstProp`: constant-return optimizations for readnone integer-return virtuals.
  - `tryICallBranchFunnel`, `applyICallBranchFunnel`: synthesize `llvm.icall.branch.funnel` dispatch helpers on x86_64 with retpoline.
  - `importResolution`: applies ThinLTO-exported WPD resolutions from `TypeIdSummary`.
  - Visibility helpers: `hasWholeProgramVisibility`, `updateVCallVisibilityInModule`, `updatePublicTypeTestCalls`, `getVisibleToRegularObjVtableGUIDs`, `updateVCallVisibilityInIndex`, `updateIndexWPDForExports`.

Dependencies/integration:
- Heavy dependence on LLVM type metadata, summary index/YAML I/O, AA, dominator trees, block frequency info, evaluator, call promotion utils, `LowerTypeTests`, and profile summary support.
- Export/import paths communicate through `TypeIdSummary::WPDRes`, additional synthetic globals/aliases, and imported symbol names.
- Interacts with CFI/type tests by preserving or synthesizing `llvm.type.test` uses when unresolved calls still require runtime checks.
- Visibility updating bridges frontend/linker assertions and WPD legality.

Risks:
- Correctness is tightly coupled to metadata quality (`MD_type`, `MD_vcall_visibility`, type test intrinsics, summary contents). Missing or stale metadata causes conservative bailouts or wrong optimization opportunities.
- Multiple modes share machinery; subtle conditions around export/import/speculative mode change legality materially.
- Promotion/naming of local targets is brittle: local summaries with multiple copies, comdats, and later exporting require careful name rewriting.
- Virtual constant propagation rewrites vtable globals/aliases and depends on alignment, padding heuristics, and evaluator success.
- Branch funnels are target-specific and gated by retpoline/x86_64 assumptions; misuse would break later lowering.
- The pass deliberately erases `MD_vcall_visibility` after lowering, affecting later GlobalDCE reasoning.

Study notes:
- Start with `DevirtModule::run()`; it shows mode dispatch and the high-level pipeline.
- `CallSlots` is the central join point between discovered callsites and `(typeid, offset)` target analysis.
- ThinLTO has two conceptually separate implementations here: `DevirtIndex` for summary-only export and `DevirtModule` for IR import/apply.
- The file also contains whole-program-visibility upgrade logic, not just call rewriting.

## `sources/llvm-project/llvm/lib/Transforms/InstCombine/CMakeLists.txt`

Purpose: defines the `LLVMInstCombine` component library build for the InstCombine transform implementation.

Important configuration:
- `add_llvm_component_library(LLVMInstCombine ...)` builds the library from the listed source files such as `InstructionCombining.cpp`, `InstCombineCalls.cpp`, `InstCombineCompares.cpp`, and other opcode/domain-specific combine units.
- `ADDITIONAL_HEADER_DIRS` exposes include roots under `llvm/Transforms` and `llvm/Transforms/InstCombine`.
- `DEPENDS intrinsics_gen` means generated intrinsic headers/tables must exist before building.
- `LINK_COMPONENTS` declares direct LLVM component dependencies: `Analysis`, `Core`, `Support`, `TransformUtils`.

Dependencies/integration:
- This is build-system glue for the InstCombine pass library, not pass logic itself.
- The source list shows InstCombine is split by operation families plus a central driver file.
- `intrinsics_gen` implies InstCombine sources consume generated intrinsic declarations/IDs.

Risks:
- Build correctness depends on this source list staying synchronized with actual implementation files; omissions silently drop functionality from the library.
- Link component declarations are minimal and must match real usage; missing components surface as build/link failures rather than runtime issues.

Study notes:
- Useful as a map of InstCombine’s internal file decomposition.
- The file confirms InstCombine is packaged as a standalone LLVM component library, which matters for pass registration/linking in downstream builds.
