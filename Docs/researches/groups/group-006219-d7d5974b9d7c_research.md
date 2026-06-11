## `sources/llvm-project/llvm/include/llvm/IR/Use.h`
- Purpose: defines `llvm::Use`, the operand edge from a `User` to a referenced `Value`, and the node stored in a `Value`'s use-list.
- Important symbols: `Value *Val`, `Use *Next`, `Use **Prev`, `User *Parent`; `set`, `swap`, `getOperandNo`, `zap`, `addToList`, `removeFromList`; implicit conversion/operators let a `Use` behave like `Value*`.
- Dependencies/integration: tightly coupled to `Value` and `User` via friendship; `Value::addUse` inserts into the per-value use-list, while `User` stores arrays of `Use`; C API bridging is exposed through `DEFINE_SIMPLE_CONVERSION_FUNCTIONS(Use, LLVMUseRef)`.
- Risks/study notes: list integrity depends on `Prev`/`Next` discipline; `Use::~Use` automatically unlinks, so lifetime/allocation strategy matters; `set` always removes then re-adds, which is central to RAUW/use-count correctness.

## `sources/llvm-project/llvm/include/llvm/IR/UseListOrder.h`
- Purpose: lightweight container for preserving/restoring LLVM use-list ordering.
- Important symbols: `UseListOrder` stores `const Value *V`, `const Function *F`, and `std::vector<unsigned> Shuffle`; `UseListOrderStack` is just `std::vector<UseListOrder>`.
- Dependencies/integration: references IR entities only by pointer and keeps ordering as a shuffle vector, so it is a serialization/printing/support-side structure rather than core IR ownership logic.
- Risks/study notes: no validation logic is present here; correctness depends on external code matching `Shuffle` length and meaning to the right `Value` and `Function`.

## `sources/llvm-project/llvm/include/llvm/IR/User.h`
- Purpose: defines `llvm::User`, the `Value` subclass for nodes that own operands (`Instruction`, `Constant`, etc.).
- Important symbols: custom allocation markers distinguish hung-off operands vs co-allocated intrusive operands and optional descriptor bytes; constructor initializes `Use` objects in-place; operand accessors include `getOperand`, `setOperand`, `getOperandUse`, iterators over `Use` and `Value*`, `dropAllReferences`, `replaceUsesOfWith`, `isDroppable`.
- Dependencies/integration: inherits `Value`, embeds or points to `Use` arrays, relies on `OperandTraits` for subclass-specific operand layout, and enforces mutation restrictions on constants in `setOperand`.
- Risks/study notes: allocation mode is part of object invariants; `NumUserOperands` is packed into `Value`; hung-off operand users must manage operand counts manually; descriptor and hung-off uses are mutually exclusive; `dropAllReferences` is a destructive pre-delete step, not a general mutation API.

## `sources/llvm-project/llvm/include/llvm/IR/VFABIDemangler.h`
- Purpose: declares parsing and representation utilities for vector-function ABI mangling/demangling.
- Important symbols: enums `VFParamKind` and `VFISAKind`; `VFParameter`, `VFShape`, `VFInfo`; helper constructors `VFShape::getScalarShape` and `VFShape::get`; namespace `VFABI` constants `_LLVM_`, `_LLVM_Scalarize_`, `MappingsAttrName`, plus APIs like `tryDemangleForVFABI`, `createFunctionType`, `getVectorVariantNames`, `setVectorVariantNames`.
- Dependencies/integration: depends on IR type/function classes, `ElementCount`, `Align`, and `CallInst`; used where LLVM maps scalar functions to vector variants and reads/writes the `"vector-function-abi-variant"` attribute.
- Risks/study notes: scalable-vector VF recovery depends on `FunctionType`, not just the mangled name; `VFShape` validation is deferred to `hasValidParameterList`; `VFInfo::isMasked` assumes at most one global predicate and that it is last.

## `sources/llvm-project/llvm/include/llvm/IR/VPIntrinsics.def`
- Purpose: X-macro registry of vector-predication intrinsics and their SelectionDAG mappings/properties.
- Important symbols: registration macros such as `BEGIN_REGISTER_VP_INTRINSIC`, `BEGIN_REGISTER_VP_SDNODE`, `HELPER_MAP_VPID_TO_VPSD`, property macros like `VP_PROPERTY_FUNCTIONAL_OPC`, `VP_PROPERTY_FUNCTIONAL_INTRINSIC`, `VP_PROPERTY_CONSTRAINEDFP`, `VP_PROPERTY_NO_FUNCTIONAL`, `VP_PROPERTY_BINARYOP`; entries cover arithmetic, casts, compares, memory ops, reductions, shuffles.
- Dependencies/integration: designed for multi-include expansion by TableGen/IR/SelectionDAG-related code; carries mask and explicit-vector-length operand positions, plus legalization positions for SDNodes.
- Risks/study notes: no include guard is intentional; consumers must define the right macros before inclusion; some intrinsics map to multiple SDNodes (`vp_ctlz`, `vp_reduce_fadd`), and some have no scalar/non-VP functional equivalent, so downstream assumptions must follow the property macros exactly.

## `sources/llvm-project/llvm/include/llvm/IR/Value.def`
- Purpose: central X-macro list of concrete `Value` categories and marker ranges.
- Important symbols: macro families `HANDLE_VALUE`, `HANDLE_CONSTANT`, `HANDLE_GLOBAL_VALUE`, `HANDLE_INSTRUCTION`, `HANDLE_MEMORY_VALUE`, `HANDLE_CONSTANT_MARKER`; enumerates constants first, then `Argument`, `BasicBlock`, metadata/inline asm, memory SSA values, and `Instruction`.
- Dependencies/integration: included by `Value.h` to build `Value::ValueTy` and marker enums; `LLVM_C_API` can suppress selected entries like `DSOLocalEquivalent` and `NoCFIValue` from C API expansions.
- Risks/study notes: ordering is semantically important for fast `isa<Constant>`/`isa<ConstantData>` range checks and for `InstructionVal` being the last enum base; changing order or marker bounds has ABI and type-check consequences.

## `sources/llvm-project/llvm/include/llvm/IR/Value.h`
- Purpose: declares `llvm::Value`, the base of LLVM IR values, including naming, use-list management, metadata attachment, pointer-stripping helpers, and RTTI support.
- Important symbols: compact bitfields for subclass id/state (`SubclassID`, `NumUserOperands`, `HasName`, `HasHungOffUses`, etc.); nested `use_iterator_impl` and `user_iterator_impl`; RAUW APIs (`replaceAllUsesWith`, `replaceNonMetadataUsesWith`, `replaceUsesWithIf`); use/user traversal; droppable-use helpers; metadata APIs; pointer and offset stripping helpers; `sortUseList` and `reverseUseList`; `ValueTy` enum populated from `Value.def`.
- Dependencies/integration: the `UseList` is the anchor used by `Use`/`User`; naming interacts with module symbol tables; metadata interacts with `MDNode`/`ValueAsMetadata`; C bindings via `DEFINE_ISA_CONVERSION_FUNCTIONS(Value, LLVMValueRef)`.
- Risks/study notes: many methods assert full module materialization before inspecting uses; `ConstantData` has no use-list; `mutateType` is explicitly dangerous; `sortUseList` rebuilds `Prev` pointers after mergesort and assumes list integrity; the hand-rolled `isa_impl` specializations depend on `Value.def` ordering.

## `sources/llvm-project/llvm/include/llvm/IR/ValueHandle.h`
- Purpose: defines smart-handle types that observe `Value` deletion and RAUW.
- Important symbols: `ValueHandleBase` with kind tag `Assert/Callback/Weak/WeakTracking`, intrusive handle list links, and callbacks `ValueIsDeleted`/`ValueIsRAUWd`; handle flavors `WeakVH`, `WeakTrackingVH`, `AssertingVH<T>`, `TrackingVH<T>`, `CallbackVH`, `PoisoningVH<T>`.
- Dependencies/integration: built directly on `Value` lifecycle hooks; DenseMap support is provided for several handle types, allowing them to serve as keys without raw dangling-pointer hazards.
- Risks/study notes: semantics differ sharply by handle kind: `WeakVH` nulls on delete, `WeakTrackingVH` follows RAUW, `AssertingVH` catches delete misuse, `TrackingVH` enforces type on dereference, `PoisoningVH` preserves raw identity but traps later use; ABI-breaking-check builds materially change behavior.

## `sources/llvm-project/llvm/include/llvm/IR/ValueMap.h`
- Purpose: provides `ValueMap<KeyT, ValueT, Config>`, a DenseMap-like container whose `Value*` keys stay safe across RAUW/deletion.
- Important symbols: `ValueMapConfig` customization points (`FollowRAUW`, `onRAUW`, `onDelete`, `getMutex`, `ExtraData`); `ValueMapCallbackVH` key wrapper; optional metadata map `MDMap`; `AtomMap` for `(InlinedAt, old atom)` remapping; iterator proxy `ValueMapIteratorImpl`.
- Dependencies/integration: uses `CallbackVH` to receive lifecycle events from `Value`; default behavior is to erase on delete and migrate mappings on RAUW; optional mutex hooks support external synchronization.
- Risks/study notes: copy/move of `ValueMap` is disabled because callbacks store the owning map pointer; RAUW callbacks can destroy the callback object mid-handler, so code carefully copies `*this`; if `FollowRAUW` is disabled, stale-key behavior becomes the caller’s responsibility.

## `sources/llvm-project/llvm/include/llvm/IR/ValueSymbolTable.h`
- Purpose: symbol table mapping names to `Value*`, with uniqueness enforcement and optional name-length capping.
- Important symbols: `ValueMap = StringMap<Value*>`, `lookup`, `makeUniqueName`, `reinsertValue`, `createValueName`, `removeValueName`, `LastUnique`, `MaxNameSize`.
- Dependencies/integration: closely tied to `Value` naming internals and list traits for arguments, basic blocks, functions, globals, and instructions; `Value::setName`/`takeName` ultimately rely on this table.
- Risks/study notes: `lookup` truncates queries when `MaxNameSize` is enforced, so effective symbol identity may be capped; uniqueness generation is stateful via `LastUnique`; insertion/removal APIs are intentionally private/friend-gated to keep the `Value`/symtab invariants aligned.

## `sources/llvm-project/llvm/include/llvm/IR/VectorTypeUtils.h`
- Purpose: small utility layer for converting between scalar, vector, and vectorized-struct IR types.
- Important symbols: `toVectorTy`, `toVectorizedStructTy`, `toScalarizedStructTy`, `isVectorizedStructTy`, `canVectorizeStructTy`, `toVectorizedTy`, `toScalarizedTy`, `isVectorizedTy`, `canVectorizeTy`, `getContainedTypes`, `getVectorizedTypeVF`, `isUnpackedStructLiteral`.
- Dependencies/integration: depends on `DerivedTypes.h` and `ElementCount`; supports generic vectorization code that must handle both plain scalar/vector types and literal struct aggregates.
- Risks/study notes: struct support is intentionally narrow: only unpacked literal structs are valid; `toVectorTy` leaves `void`, `metadata`, and scalar EC unchanged; the header explicitly warns that a “vectorized struct” does not imply legal load/store interleaving behavior.

## `sources/llvm-project/llvm/include/llvm/IR/Verifier.h`
- Purpose: declares module/function verification APIs and the TBAA-specific verifier helper.
- Important symbols: `TBAAVerifier` with caches `TBAABaseNodes` and `TBAAScalarNodes`, plus helpers for base-node and scalar-node validation; top-level APIs `verifyFunction`, `verifyModule`, `createVerifierPass`; new-PM types `VerifierAnalysis` and `VerifierPass`.
- Dependencies/integration: uses `PassManager` for analysis/pass wrappers; verification can distinguish IR breakage from debug-info breakage; TBAA verification traverses metadata attached to instructions.
- Risks/study notes: this header exposes interfaces only, so exact verifier coverage lives elsewhere; callers can choose fatal vs non-fatal pass behavior; `BrokenDebugInfo` allows debug-info failures to be reported without treating the whole module as invalid.

## `sources/llvm-project/llvm/include/llvm/IR/pch.h`
- Purpose: precompiled-header aggregation point for LLVMCore.
- Important symbols: none beyond the curated include list covering core IR classes, analyses, builders, pass manager, pattern matchers, and support PCH.
- Dependencies/integration: intended to accelerate compilation by front-loading frequently used LLVM IR headers into a single PCH unit.
- Risks/study notes: this is a build-time convenience header, not a semantic API surface; changes here mainly affect compile-time cost and PCH invalidation breadth.

## `sources/llvm-project/llvm/include/llvm/IRPrinter/IRPrintingPasses.h`
- Purpose: declares new-pass-manager passes for printing LLVM IR at module or function granularity.
- Important symbols: `PrintModulePass` with `OS`, `Banner`, `ShouldPreserveUseListOrder`, `EmitSummaryIndex`; `PrintFunctionPass` with `OS` and `Banner`; both expose `run(...) -> PreservedAnalyses`.
- Dependencies/integration: consumes `PassManager` interfaces and `raw_ostream`; module printing can preserve use-list order, which matters for deterministic textual output/debugging.
- Risks/study notes: output behavior is configurable but implementation is elsewhere; use-list preservation likely trades off against normal canonical ordering/printing defaults.

## `sources/llvm-project/llvm/include/llvm/IRReader/IRReader.h`
- Purpose: front-door APIs for loading LLVM IR, auto-detecting bitcode vs textual assembly.
- Important symbols: `getLazyIRModule`, `getLazyIRFileModule`, `parseIR`, `parseIRFile`; optional `ShouldLazyLoadMetadata`, `ParserCallbacks`, `AsmParserContext *`.
- Dependencies/integration: bridges `MemoryBuffer`/filenames, bitcode reader, and asm parser; lazy-loading variants take ownership of buffers or open files and defer function-body deserialization.
- Risks/study notes: lazy and eager parse paths have different semantics/performance; `parseIR` permits parser callbacks and parser-context capture, which is relevant for tooling that needs source-location or data-layout override behavior.

## `sources/llvm-project/llvm/include/llvm/InitializePasses.h`
- Purpose: declares legacy pass-registry initialization entry points across LLVM subsystems and individual passes.
- Important symbols: coarse initializers like `initializeCore`, `initializeIPO`, `initializeCodeGen`, plus a very large set of `initialize...Pass` declarations for concrete legacy passes/analyses.
- Dependencies/integration: centered on `PassRegistry`; this is part of legacy pass-manager/plugin registration plumbing rather than pass execution logic.
- Risks/study notes: declaration volume reflects broad binary surface; consumers must initialize the right libraries/passes before constructing legacy pipelines; naming is exact and stability matters for out-of-tree tools.

## `sources/llvm-project/llvm/include/llvm/InterfaceStub/ELFObjHandler.h`
- Purpose: declares ELF binary stub read/write helpers for interface-stub support.
- Important symbols: `ifs::readELFFile(MemoryBufferRef)` returning `Expected<std::unique_ptr<IFSStub>>`; `ifs::writeBinaryStub(FilePath, Stub, WriteIfChanged)`.
- Dependencies/integration: sits on top of `IFSStub`, `MemoryBufferRef`, and LLVM `Error`/`Expected`; connects textual/structured interface stubs to ELF binary stub artifacts.
- Risks/study notes: actual ELF class/target selection is deferred to implementation; `WriteIfChanged` implies timestamp-preserving behavior important for reproducible or incremental builds.

## `sources/llvm-project/llvm/include/llvm/InterfaceStub/IFSHandler.h`
- Purpose: declares text `.ifs` interface-stub parsing, emission, target override/validation, and symbol filtering.
- Important symbols: `IFSVersionCurrent(3, 0)`; `readIFSFromBuffer`, `writeIFSToOutputStream`, `overrideIFSTarget`, `validateIFSTarget`, `stripIFSTarget`, `filterIFSSyms`, `parseTriple`.
- Dependencies/integration: operates on `IFSStub` and target enums/types; provides the transformation layer between raw YAML-like text input and normalized stub metadata.
- Risks/study notes: many operations mutate the passed `IFSStub`; target fields are partially optional, so validation/override order matters; symbol filtering can drop undefined symbols and exclusions, affecting ABI surface.

## `sources/llvm-project/llvm/include/llvm/InterfaceStub/IFSStub.h`
- Purpose: defines the in-memory schema for interface stubs and ELF/IFS conversion helpers.
- Important symbols: enums `IFSSymbolType`, `IFSEndiannessType`, `IFSBitWidthType`; structs `IFSSymbol`, `IFSTarget`, `IFSStub`, `IFSStubTriple`; conversion APIs between IFS enums and ELF encoding values.
- Dependencies/integration: shared model for both textual `.ifs` and binary ELF stub handlers; `IFSStubTriple` exists specifically to satisfy YAML trait-mapping constraints.
- Risks/study notes: many fields are optional, so “empty” target state is valid; enum `Unknown` sentinels deliberately sit outside normal encoding ranges; copy/move constructors are ABI-exported, implying use across library boundaries.

## `sources/llvm-project/llvm/include/llvm/LTO/Config.h`
- Purpose: central configuration object for LTO and ThinLTO behavior.
- Important symbols: `lto::Config` fields cover target/codegen (`CPU`, `Options`, `MAttrs`, `RelocModel`, `CodeModel`, `CGOptLevel`, `CGFileType`, `OptLevel`), verification, visibility, profiles, remarks, debug/stats, pass plugins, pass-pipeline overrides, module hooks, combined-index hook, save-temps, and pass-tuning options; `LTOLLVMContext` applies config to an `LLVMContext`.
- Dependencies/integration: used by `lto::LTO`, backend helpers, and legacy LTO codegen; hooks let linkers inject save-temps and inspection points across regular LTO and ThinLTO phases.
- Risks/study notes: comments explicitly note some fields must participate in cache-key computation; many booleans materially change optimization semantics; hooks must be thread-safe and may abort task processing by returning `false`.

## `sources/llvm-project/llvm/include/llvm/LTO/LTO.h`
- Purpose: declares the main modern LTO orchestration API, plus ThinLTO utilities and the client-facing `InputFile` abstraction.
- Important symbols: top-level helpers `thinLTOResolvePrevailingInIndex`, `thinLTOInternalizeAndPromoteInIndex`, `computeLTOCacheKey`; `lto::InputFile` and nested `Symbol`; ThinLTO backend abstractions `ThinBackendProc`, `ThinBackend`, and backend factory functions; `lto::LTO` with `add`, `getMaxTasks`, `run`, runtime-libcall symbol helpers; `SymbolResolution`.
- Dependencies/integration: bridges bitcode symbol tables, summary index, import/export planning, task scheduling, caching, thread pools, diagnostics, and linker-provided symbol resolutions.
- Risks/study notes: `LTO` tracks cross-module global resolution state and internalization partitions, so add/run ordering matters; task count is an upper bound, not a guaranteed output count; `InputFile` has special cases for fat LTO objects, archives, and distributed compilation serialization.

## `sources/llvm-project/llvm/include/llvm/LTO/LTOBackend.h`
- Purpose: declares the backend-phase APIs that run optimization/codegen for regular LTO and ThinLTO modules.
- Important symbols: `opt`, `backend`, `thinBackend`, `finalizeOptimizationRemarks`, `findThinLTOModule`, `initImportList`.
- Dependencies/integration: consumes `Config`, `ModuleSummaryIndex`, `FunctionImporter` data, `BitcodeModule`, and stream callbacks; intended both for internal LTO use and standalone/distributed ThinLTO backend drivers.
- Risks/study notes: `thinBackend` has several operational modes controlled by `ModuleMap`, `CodeGenOnly`, IR stream callback, and command args; import planning correctness depends on consistent summary/index data handed in from the thin-link phase.

## `sources/llvm-project/llvm/include/llvm/LTO/legacy/LTOCodeGenerator.h`
- Purpose: legacy C++ driver behind the old `lto_code_gen_t` API, handling merged-module optimization and code generation.
- Important symbols: `LTOCodeGenerator` methods for module ingestion (`addModule`, `setModule`), target/debug options, preservation/internalization controls, debug-option parsing, IR dumping, optimization, single-file/object-buffer compilation, parallel partitioned compilation, diagnostics; global option `EnableLTOInternalization`.
- Dependencies/integration: wraps `lto::Config`, `LTOModule`, `TargetMachine`, `Linker`, optimization remarks, and legacy command-line option plumbing.
- Risks/study notes: stateful lifecycle is important: adding modules resets verification state, `verifyMergedModuleOnce` gates later work, and several booleans (`ShouldInternalize`, `ShouldEmbedUselists`, `ShouldRestoreGlobalsLinkage`) alter emitted symbol/linkage behavior; this is legacy API surface alongside the newer `lto::LTO`.

## `sources/llvm-project/llvm/include/llvm/LTO/legacy/LTOModule.h`
- Purpose: legacy wrapper implementing `lto_module_t`, with facilities for creating modules from files/buffers and exposing symbol/linker-option metadata.
- Important symbols: creation helpers `createFromFile`, `createFromOpenFile`, `createFromBuffer`, `createInLocalContext`; bitcode probes `isBitcodeFile`, `isBitcodeForTarget`, `getProducerString`; symbol accessors and asm-undefined tracking; `createInputFile` bridge to modern `lto::InputFile`; Mach-O CPU queries and ctor/dtor detection.
- Dependencies/integration: owns or borrows `LLVMContext`, `Module`, `MemoryBufferRef`, `ModuleSymbolTable`, and `TargetMachine`; parses metadata and symbols from both IR and module-level asm.
- Risks/study notes: symbol tables are split across defined, undefined, and asm-undefined collections to resolve tentative definitions and linker-facing attributes; the constructor is private, enforcing factory creation; comments note target initialization prerequisites for correct module creation.
