## `sources/llvm-project/llvm/lib/IR/Intrinsics.cpp`
- Purpose: central implementation for LLVM intrinsic naming, type decoding, signature validation, declaration lookup/insertion, and remangling.
- Important symbols: `getMangledTypeStr()` encodes overload type suffixes; `getIntrinsicInfoTableEntries()` decodes generated IIT signature tables from `IntrinsicImpl.inc`; `DecodeFixedType()` reconstructs `Type*`; `matchIntrinsicType()` and `isSignatureValid()` enforce `.td` signature constraints, including deferred checks for forward references; `lookupIntrinsicID()` resolves names back to `Intrinsic::ID`.
- Dependencies/configuration: heavily driven by generated tables/macros from `llvm/IR/IntrinsicImpl.inc` and `ConstrainedOps.def`; depends on `Module` for unique naming of unnamed/literal overload types; integrates target-specific intrinsic headers and `TargetExtType`.
- Integration role: this is the bridge between TableGen intrinsic specs and runtime IR APIs like `Intrinsic::getType`, `getOrInsertDeclaration`, `isOverloaded`, and `remangleIntrinsicFunction`.
- Risks: logic is assertion-heavy; name stability depends on mangling rules staying in sync with type system changes; lookup and validation depend on exact generated IIT encodings; malformed forward-reference cases still have some fallback error text rather than rich diagnostics.
- Study notes: follow the pipeline `IntrinsicImpl.inc` encoding -> `DecodeIITType` -> `DecodeFixedType` / `matchIntrinsicType`; the name lookup path (`findTargetSubtable` + `lookupLLVMIntrinsicByName`) is separate from overload-type validation.

## `sources/llvm-project/llvm/lib/IR/LLVMContext.cpp`
- Purpose: public `LLVMContext` wrapper around `LLVMContextImpl`, exposing context-wide registries and process state for IR construction, diagnostics, metadata IDs, remark streaming, and per-context defaults.
- Important symbols: constructor seeds fixed metadata kinds, operand bundle tags, and sync scopes with drift-checking asserts; `diagnose()` routes diagnostics through handlers and remark streamers; `addModule/removeModule/generateMachineFunctionNum()` manage module ownership bookkeeping; `getMDKindID`, bundle-tag, sync-scope, GC-name, ODR debug type, pass-gate, and target-default APIs expose mutable context state.
- Dependencies/configuration: uses `LLVMContextImpl`, `DiagnosticHandler`, `LLVMRemarkStreamer`, `remarks::RemarkStreamer`, and `OptPassGate`; hotness/misexpect settings are stored as optionals with “auto”/disabled/manual semantics.
- Integration role: shared state hub for IR producers, optimizers, diagnostics, and codegen-facing bookkeeping.
- Risks: a lot of global mutable state is centralized here; APIs like `getGC()` mutate by lookup/insertion semantics; handler/gate lifetime is partly external (`setOptPassGate` stores a raw pointer).
- Study notes: `diagnose()` is the key dispatch path; constructor assertions show which IDs must stay ABI-stable across public enums and internal registries.

## `sources/llvm-project/llvm/lib/IR/LLVMContextImpl.cpp`
- Purpose: implements the private storage/teardown behavior behind `LLVMContext`.
- Important symbols: constructor prebuilds canonical scalar/integer/byte type instances; destructor performs ordered cleanup of owned modules, metadata graphs, value/metadata bridges, uniqued constants, attribute nodes, and debug structures; bundle-tag/sync-scope helpers provide ID interning; `getOptPassGate()` falls back to global opt-bisect state.
- Dependencies/configuration: coupled to `LLVMContextImpl.h` storage layout, metadata class sets from `Metadata.def`, and constant uniquing containers from `ConstantsContext.h`.
- Integration role: owns nearly all context-lifetime uniquing tables and caches used by IR types, constants, metadata, and diagnostics.
- Risks: destruction order is correctness-critical because many structures hold backreferences; the code relies on asserts to catch leaked metadata/debug records; sync-scope lookup by ID is linear.
- Study notes: the destructor is the main thing to study here; it documents ownership boundaries and the expected teardown sequence for IR object graphs.

## `sources/llvm-project/llvm/lib/IR/LLVMContextImpl.h`
- Purpose: defines the full private data model for `LLVMContext`, including uniquing keys for types/metadata and the storage for virtually all context-owned IR state.
- Important symbols: `DenseMapInfo<APFloat>`, `AnonStructTypeKeyInfo`, `FunctionTypeKeyInfo`, and `TargetExtTypeKeyInfo` drive type uniquing; `MDNodeOpsKey`, `MDNodeKeyImpl<>`, `MDNodeSubsetEqualImpl<>`, and `MDNodeInfo<>` define metadata hashing/equality; `LLVMContextImpl` contains caches for constants, types, metadata attachments, bundle tags, sync scopes, debug ODR maps, pass-gate pointer, and trailing debug records.
- Dependencies/configuration: pulls in most IR core headers plus `ConstantsContext.h`; many metadata specializations intentionally hash only subsets of fields for performance, relying on full equality afterward.
- Integration role: this header is the internal schema for LLVM IR context state, and the metadata/type uniquing policy lives here, not in the public `LLVMContext` API.
- Risks: hash/equality subset rules are subtle and performance-sensitive; many tables store raw pointers with context-lifetime assumptions; comments document cases where intentionally weaker hashes trade correctness checks for speed.
- Study notes: focus first on `LLVMContextImpl` fields, then on the key structs for `FunctionType`, anonymous structs, target extension types, and debug metadata nodes.

## `sources/llvm-project/llvm/lib/IR/LLVMRemarkStreamer.cpp`
- Purpose: converts LLVM optimization diagnostics into serializable `remarks::Remark` objects and installs/uninstalls remark streaming on an `LLVMContext`.
- Important symbols: `toRemarkType()` maps `DiagnosticKind` to `remarks::Type`; `toRemarkLocation()` serializes source locations; `LLVMRemarkStreamer::toRemark()` copies pass name, remark name, function name, hotness, and arguments; `setupLLVMOptimizationRemarks()` configures serializers for file or stream output; `finalizeLLVMOptimizationRemarks()` tears streamers down.
- Dependencies/configuration: depends on `remarks::parseFormat`, `createRemarkSerializer`, `RemarkStreamer::setFilter`, `ToolOutputFile`, and `LLVMContext` hotness settings.
- Integration role: used by the diagnostic pipeline so optimization remarks can be emitted in YAML/other supported formats without passes talking directly to serializers.
- Risks: setup is multi-stage and can fail on format, file, or regex filter creation; serializer ownership is manually released during teardown/error paths.
- Study notes: there are two setup entry points with near-identical logic; compare them to understand which parts are purely I/O policy versus context installation.

## `sources/llvm-project/llvm/lib/IR/LegacyPassManager.cpp`
- Purpose: full implementation of LLVM’s legacy pass manager stack, including module/function managers, analysis scheduling, invalidation, debug tracing, and “on-the-fly” lower-level analyses.
- Important symbols: `PassDebugging` CLI option controls tracing; `PMTopLevelManager` owns scheduling and last-user tracking; `PMDataManager` manages available/preserved analyses and pass freeing; `FunctionPassManagerImpl`, `FPPassManager`, `MPPassManager`, and `PassManagerImpl` run passes at different scopes; `emitInstrCountChangedRemark()` emits `size-info` diagnostics when enabled.
- Dependencies/configuration: uses pass registry metadata (`PassInfo`), `AnalysisUsage`, `AnalysisResolver`, time profiling, pretty-stack integration, and `LLVMContext::yield()` for cooperative interruption points.
- Integration role: the legacy optimization pipeline runtime; it resolves dependencies, injects printer passes, materializes function analyses on demand for module passes, and owns pass object lifetimes.
- Risks: scheduling/invalidation logic is complex and heavily assertion-driven; correctness depends on passes accurately declaring required/preserved analyses and change flags; missing registry entries or depth mismatches become fatal.
- Study notes: study the hierarchy in order: `PMTopLevelManager::schedulePass` -> `PMDataManager::add/removeNotPreservedAnalysis` -> `FPPassManager::runOnFunction` / `MPPassManager::runOnModule`; the “on-the-fly” analysis path is in `MPPassManager::addLowerLevelRequiredPass/getOnTheFlyPass`.

## `sources/llvm-project/llvm/lib/IR/MDBuilder.cpp`
- Purpose: convenience factory for constructing common metadata nodes with stable operand layouts.
- Important symbols: builders for `fpmath`, branch weights, function entry counts, ranges, callback encodings, RTTI prologues, PC sections, pseudo-probe descriptors, LLVM stats, and a large family of TBAA nodes/tags; `mergeCallbackEncodings()` appends callback encodings while asserting unique callee indices; `createMutableTBAAAccessTag()` strips immutability from old/new-format tags.
- Dependencies/configuration: depends on `MDString`, `ConstantAsMetadata`, `ConstantInt/FP`, `Function`, and profiling label constants from `ProfDataUtils.h`.
- Integration role: shared helper used by frontends and passes to emit metadata without manually re-encoding operand conventions.
- Risks: several builders intentionally return `nullptr` for degenerate cases (`createFPMath(0)`, full-range metadata); TBAA helpers support multiple schema versions and infer format from operands, so callers must pass correctly shaped nodes.
- Study notes: treat this file as a catalog of metadata wire formats; each helper name usually matches the consuming metadata kind directly.

## `sources/llvm-project/llvm/lib/IR/Mangler.cpp`
- Purpose: target-aware symbol mangling helper for IR globals/functions and COFF linker-directive emission.
- Important symbols: `getNameWithPrefixImpl()` applies DataLayout-driven prefixes and honors the `\1` “do not mangle” escape; `Mangler::getNameWithPrefix()` handles private/linker-private cases, anonymous globals, and Microsoft calling convention special cases; `addByteCountSuffix()` computes stdcall/fastcall/vectorcall suffixes; COFF helpers emit `/EXPORT`, `/INCLUDE`, and exclude-symbol directives; `getArm64ECMangledFunctionName()` / `getArm64ECDemangledFunctionName()` handle ARM64EC name translation.
- Dependencies/configuration: driven by `DataLayout`, `CallingConv`, `Triple`, `GlobalValue`/`Function`, and demangler helpers for ARM64EC insertion points.
- Integration role: shared low-level utility for asm/object emission and linker option generation, especially on COFF/Windows targets.
- Risks: behavior is highly target- and calling-convention-specific; byte-count suffix calculation depends on ABI-relevant attributes like `sret`, `byval`, and `inalloca`; directive quoting only permits a restricted safe character set.
- Study notes: separate the generic prefixing path from the Microsoft ABI special cases; COFF export/include helpers build on the same mangling core.

## `sources/llvm-project/llvm/lib/IR/MemoryModelRelaxationAnnotations.cpp`
- Purpose: parser, serializer, combiner, and compatibility checker for MMRA (`MD_mmra`) metadata attached to memory-ordering-relevant instructions.
- Important symbols: `MMRAMetadata(MDNode*)` parses either a single tag tuple or a tuple of tag tuples into `(prefix, suffix)` pairs; `isTagMD()` validates the expected 2-string schema; `getTagMD()` / `getMD()` rebuild metadata; `combine()` keeps tags only for prefixes present in both inputs; `isCompatibleWith()` checks prefix-wise compatibility; `canInstructionHaveMMRAs()` gates supported instruction classes.
- Dependencies/configuration: depends on `Instruction` subclasses, `Metadata`, and the `LLVMContext::MD_mmra` metadata kind.
- Integration role: provides the semantic utility layer for passes that need to read, merge, or validate memory-model relaxation annotations.
- Risks: parsing is assert-based and not recoverable on malformed metadata; `hasTagWithPrefix()` and compatibility checks are linear in stored tag count; `combine()` always returns a tuple node, even if the result is empty.
- Study notes: the key semantic distinction is exact-tag matching within shared prefixes; prefixes act like independent annotation namespaces rather than simple flat labels.
