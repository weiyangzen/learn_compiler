## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/WaitingOnGraph.h`
- Purpose: header-only dependency tracker for ORC symbol emission. It models emitted, pending, ready, and failed states without storing ready/failed nodes explicitly; those are supplied via `GetExternalStateFn`.
- Core types: `WaitingOnGraph<ContainerIdT, ElementIdT>`, `ElementSet`, `ContainerElementsMap`, `SuperNode`, `SuperNodeBuilder`, `SimplifyResult`, `EmitResult`, `OpRecorder`.
- Important mechanics: symbols are grouped into `SuperNode`s by identical dependency sets; `simplify` hoists intra-batch dependencies and pre-coalesces nodes; `emit` merges a simplified batch into graph state and returns newly ready/failed supernodes; `fail` propagates explicit failures through pending nodes.
- Internal data structures: `ElemToSuperNodeMap` maps `(container, element)` to owning supernode, `SuperNodeDepsMap` stores supernode-to-dependants edges, `Coalescer` canonicalizes by hashed dependency maps.
- Dependencies: LLVM ADTs (`DenseMap`, `DenseSet`, `SmallVector`, hashing, sorting) and `raw_ostream` for `validate`.
- Integration role: this is ORC’s low-level emission scheduling primitive. External code is expected to hold a mutex, pre-build local graphs with `SuperNodeBuilder`, optionally record operations through `OpRecorder`, and maintain external ready/failed state.
- Risks/study notes: correctness depends on keeping `Defs`/`Deps` and `ElemToPendingSN` synchronized; `processReadyOrFailed` conditionally unmaps defs, so mapping ownership is delicate; `propagateDeps` computes transitive closure iteratively and may be costly on dense graphs; `validate` is useful for invariants like “pending nodes must have non-empty deps”.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/WaitingOnGraphOpReplay.h`
- Purpose: text record/replay utilities for `WaitingOnGraph` operations, mainly for debugging, regression capture, and deterministic re-execution.
- Recorder: `WaitingOnGraphOpStreamRecorder` implements `WaitingOnGraph::OpRecorder`, serializing `simplify-and-emit`, `fail`, and `end` records to a `raw_ostream`. It assigns stable integer IDs to containers and per-container element IDs.
- Replay side: `WaitingOnGraphOpReplay` defines `SimplifyAndEmitOp`, `FailOp`, `Op` (`std::variant`), `Replayer`, `OpParser`, and `OpIterator`.
- `Replayer` integration: it keeps separate `Ready` and `Failed` external state maps and feeds them back into `Graph::emit` via the `ExternalState` callback, mirroring how the main graph API expects external ready/failed nodes.
- Parsing API: `readWaitingOnGraphOpsFromBuffer` returns a `fallible_iterator` range; parse errors surface through `llvm::Error`.
- Dependencies: `WaitingOnGraph.h`, `fallible_iterator`, `Error`, `StringRef`, `Twine`, `Expected`, plus standard mutex/variant/optional types.
- Risks/study notes: parser accepts integer container/element IDs only, so custom recorder subclasses must keep emitted format consistent with parser expectations; `OpIterator` copy reparses from `PrevInput`, which is subtle but avoids copying move-only ops.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/RTDyldMemoryManager.h`
- Purpose: public memory-manager interface layer for MCJIT/RuntimeDyld, bridging object loading, EH-frame registration, and symbol resolution.
- Class layout: `MCJITMemoryManager` extends `RuntimeDyld::MemoryManager` and adds the `ExecutionEngine*`-aware `notifyObjectLoaded`; `RTDyldMemoryManager` further mixes in `LegacyJITSymbolResolver`.
- Important APIs: `registerEHFramesInProcess`, `deregisterEHFramesInProcess`, `registerEHFrames`, `deregisterEHFrames`, `getSymbolAddressInProcess`, legacy `getSymbolAddress`, `findSymbol`, legacy logical-dylib lookup, `findSymbolInLogicalDylib`, `getPointerToNamedFunction`.
- Compatibility role: this header preserves older MCJIT/RuntimeDyld customization points while steering users toward `findSymbol`/`findSymbolInLogicalDylib` and `JITSymbol` flags instead of raw addresses.
- Dependencies: `llvm-c/ExecutionEngine.h` for C bindings, `JITSymbol`, `RuntimeDyld`, `CBindingWrapping.h`.
- ABI/tooling relevance: `DEFINE_SIMPLE_CONVERSION_FUNCTIONS` exposes `RTDyldMemoryManager` to the C API as `LLVMMCJITMemoryManagerRef`.
- Risks/study notes: the default `findSymbol*` methods treat addresses as strong exported symbols, which can misrepresent weak/non-exported semantics; legacy raw-address overrides remain available but are explicitly deprecated.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/RuntimeDyld.h`
- Purpose: main public API for LLVM’s runtime dynamic linker used by MCJIT and some ORC paths.
- Error model: `RuntimeDyldError` is a dedicated `ErrorInfo` subclass for linker-originated failures.
- Major nested types: `LoadedObjectInfo` exposes section-ID/load-address mapping and debug-object access; `MemoryManager` defines allocation, EH-frame registration, finalization, optional reservation, TLS allocation, and post-load notification hooks.
- Main operations: `loadObject`, `resolveRelocations`, `mapSectionAddress`, `registerEHFrames`, `finalizeWithMemoryManagerLocking`, symbol lookups (`getSymbolLocalAddress`, `getSymbolSectionID`, `getSymbol`, `getSymbolTable`), section inspection (`getSectionContent`, `getSectionLoadAddress`).
- Integration role: `RuntimeDyld` owns a `RuntimeDyldImpl` pimpl and delegates allocation to a user-supplied `MemoryManager` plus symbol resolution to `JITSymbolResolver`.
- ORC bridge: experimental `jitLinkForORC` asynchronously constructs/uses a `RuntimeDyld` via CPS callbacks `OnLoaded` and `OnEmitted`.
- Dependencies: object-file APIs, debug info context, `JITSymbol`, `Error`, `FunctionExtras`, `LoadedObjectInfo`.
- Risks/study notes: `setProcessAllSections` must be called before any load; `MemoryManager::FinalizationLocked` and `finalizeWithMemoryManagerLocking` are specifically about recursive finalization across shared memory managers; target vs local section addresses are distinct and remapping-aware.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/RuntimeDyldChecker.h`
- Purpose: declarative verifier for RuntimeDyld relocation correctness, using an expression language over symbols, sections, instruction operands, and memory contents.
- Core API: `RuntimeDyldChecker` constructor takes callback set for symbol/section/stub/GOT lookup plus target properties (`endianness`, `Triple`, `CPU`, `SubtargetFeatures`); public methods are `check`, `checkAllRulesInBuffer`, `getSectionAddr`, and `getSectionLoadAddress`.
- `MemoryRegionInfo`: compact descriptor for either real content or zero-fill plus target address and target-specific flags.
- Expression model: documented grammar supports equality checks, pointer arithmetic, bit slicing, memory dereference by byte width, `decode_operand`, `next_pc`, `stub_addr`, `got_addr`, and `section_addr`.
- Integration role: intended for test frameworks and dyld validation tools rather than production linking; implementation is hidden behind `RuntimeDyldCheckerImpl`.
- Dependencies: ORC symbol string pool, endian helpers, target parser components, JIT symbol address type.
- Risks/study notes: much behavior is callback-defined, so checker precision depends on host-provided symbol/section metadata; `MemoryRegionInfo` uses one-bit `Initialized` plus pointer-null meaning zero-fill, so misuse of constructors/setters would be easy if extended carelessly.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/SectionMemoryManager.h`
- Purpose: stock section-based `RTDyldMemoryManager` for MCJIT/RuntimeDyld that allocates code/RO-data/RW-data memory and later applies permissions.
- Extensibility: nested `MemoryMapper` abstracts OS page allocation/protection/release; constructor can take a custom mapper or default to an internal one.
- Allocation model: separate `MemoryGroup`s for code, RO data, and RW data track `AllocatedMem`, `PendingMem`, `FreeMem`, and a `Near` block for locality-sensitive allocations.
- Important APIs: `needsToReserveAllocationSpace`, `reserveAllocationSpace`, `allocateCodeSection`, `allocateDataSection`, `finalizeMemory`, `invalidateInstructionCache`.
- ABI/tooling relevance: `reserveAllocationSpace` is explicitly for contiguous preallocation, notably to satisfy ARM offset constraints.
- Dependencies: `RTDyldMemoryManager`, `sys::MemoryBlock`, `SmallVector`, `Align`.
- Integration role: this is the default practical memory manager many JIT clients use instead of writing a custom `RuntimeDyld::MemoryManager`.
- Risks/study notes: all sections are initially RW and only become executable/safely protected at finalization time; pending/free bookkeeping is nontrivial, especially when reserve-allocation mode forbids fallback system allocations.

## `sources/llvm-project/llvm/include/llvm/FileCheck/FileCheck.h`
- Purpose: public C++ API for using FileCheck as a library, including configuration, parsing, matching, and diagnostic capture.
- Configuration: `FileCheckRequest` captures prefix lists, whitespace/case behavior, implicit negatives, variable scoping, DAG overlap compatibility, and verbosity flags.
- Directive typing: `Check::FileCheckKind`, `FileCheckKindModifier`, and `FileCheckType` represent parsed directive kinds plus count and literal-match modifier.
- Diagnostic model: abstract `FileCheckDiag` hierarchy splits match-result diagnostics (`MatchFoundDiag`, `MatchNoneDiag`) from follow-up notes (`MatchFuzzyDiag`, `MatchCustomNoteDiag`); `FileCheckDiagList` associates note diagnostics with the most recent match result.
- Main engine: `FileCheck` owns request state, pattern context, and parsed `CheckStrings`; public entry points are `readCheckFile`, `ValidateCheckPrefixes`, `CanonicalizeFile`, and `checkInput`.
- Dependencies: regex, source locations (`SMLoc`, `SMRange`), memory buffers, source manager, LLVM casting support.
- Integration role: this header exposes both end-user matching behavior and structured diagnostics suitable for IDE/testing tooling instead of just stderr text.
- Risks/study notes: some diagnostics distinguish “not successful” from “error” (`Discarded` vs true failure); `FileCheckDiagList::adjustPrevMatchFoundDiag` assumes the last match result is a `MatchFoundDiag`, so caller sequencing matters.

## `sources/llvm-project/llvm/include/llvm/Frontend/Atomic/Atomic.h`
- Purpose: shared frontend/codegen helper abstraction for emitting atomic operations, including direct IR atomics and libcalls.
- Core abstraction: `AtomicInfo` stores builder, atomic/value type sizes, alignments, libcall policy, and an alloca insertion point. Derived classes must provide pointer access, TBAA decoration, and `CreateAlloca`.
- Important APIs: `shouldCastToInt`, `EmitAtomicLoadOp`, `EmitAtomicLibcall`, `EmitAtomicCompareExchangeLibcall`, `EmitAtomicCompareExchangeOp`, `EmitAtomicCompareExchange`, `EmitAtomicLoadLibcall`, `EmitAtomicStoreLibcall`.
- Configuration knobs: `UseLibcall`, `AtomicSizeInBits` vs `ValueSizeInBits`, `AtomicAlign` vs `ValueAlign`, and `hasPadding()` all guide whether the frontend can use direct IR operations or needs helper calls/casts.
- Dependencies: `IRBuilder`, `Module`, IR types/instructions/constants, `Align`.
- Integration role: this is a reusable frontend-facing layer for language frontends that need LLVM IR generation for C/C++-style atomic semantics.
- Risks/study notes: the header exposes the abstraction boundary but not policy details; `getAtomicSizeValue` hardcodes `size_t` as 64-bit in this shared layer, with a TODO noting target-specific future work.

## `sources/llvm-project/llvm/include/llvm/Frontend/CMakeLists.txt`
- Purpose: top-level build configuration for LLVM frontend include-side generation.
- Content: only adds `OpenACC` and `OpenMP` subdirectories.
- Integration role: this file is the entry point that enables directive-related TableGen outputs under `llvm/Frontend`.
- Study note: there is no generic frontend target here; generated artifacts are delegated to subdirectory `CMakeLists.txt` files.

## `sources/llvm-project/llvm/include/llvm/Frontend/Debug/Options.h`
- Purpose: shared frontend enums for debug-info emission policy.
- Important enums: `DebugInfoFormat` (`DIF_DWARF`, `DIF_CodeView`), `DebugInfoKind` (from `NoDebugInfo` through `UnusedTypeInfo`), and `DebugTemplateNamesKind` (`Full`, `Simple`, `Mangled`).
- Integration role: intended to be shared by frontends like clang/flang when selecting backend debug emission behavior.
- Study notes: comments document semantic gradations between “location tracking only”, “directives only”, line-table-only, reduced-size debug, full debug, and unused-type retention. This file is purely declarative.

## `sources/llvm-project/llvm/include/llvm/Frontend/Directive/DirectiveBase.td`
- Purpose: TableGen schema for directive languages such as OpenMP/OpenACC, defining the metadata model that downstream `.td` files populate.
- Major schema records: `DirectiveLanguage`, `Versioned`, `Spelling`, `EnumVal`, `Clause`, `VersionedClause`, `Association`, `Category`, `SourceLanguage`, `Directive`.
- Key configuration points: per-language namespace/prefix control, version ranges, default spellings/clauses/directives, enum exposure, bitmask-enum generation, flang/clang class names, clause multiplicity rules, directive associations/categories/language availability.
- Integration role: this is the base meta-language consumed by TableGen backends like `--gen-directive-decl` and `--gen-directive-impl`.
- Dependencies: purely TableGen; no C++ includes except conceptual downstream generation.
- Risks/study notes: `AS_FromLeaves` is special-cased by TableGen rather than becoming a real enum value; comments explicitly constrain overlap among allowed/required clause lists, so authoring higher-level `.td` files must respect those invariants.

## `sources/llvm-project/llvm/include/llvm/Frontend/Directive/Spelling.h`
- Purpose: small runtime helper API for versioned directive/clause spellings generated from TableGen data.
- Core types: `directive::VersionRange` with ordering semantics, `directive::Spelling` pairing `StringRef Name` and supported version range.
- Exported function: `FindName(iterator_range<const Spelling *>, unsigned Version)` returns the matching spelling for a version.
- Integration role: generated directive/clause code can expose arrays of `Spelling`, and this header provides the stable lookup interface.
- Dependencies: `StringRef`, `iterator_range`, `Compiler.h`, `tuple`, `limits`.
- Study note: version `0` is treated specially as part of the default max range logic, matching comments in `VersionRange`.

## `sources/llvm-project/llvm/include/llvm/Frontend/Driver/CodeGenOptions.h`
- Purpose: shared frontend driver-side codegen options, especially vector-library and profiling mode selection.
- Important enums: `llvm::driver::VectorLibrary` enumerates supported `-fveclib=` choices; `ProfileInstrKind` enumerates profiling instrumentation modes.
- Exported functions: `convertDriverVectorLibraryToVectorLibrary`, `createTLII`, `getDefaultProfileGenName`.
- Configuration note: comments explain why vector-library enum storage had to expand from 3 to 4 bits in consuming option-definition files because there are now 9 values including `NoLibrary`.
- Integration role: bridges frontend option parsing to backend `TargetLibraryInfoImpl` creation.
- Risks/study notes: the bitcount warning is easy to miss but important for ABI/config synchronization with `CodeGenOptions.def`; this header itself does not enforce it.

## `sources/llvm-project/llvm/include/llvm/Frontend/HLSL/CBuffer.h`
- Purpose: utilities for reading and manipulating HLSL constant-buffer metadata embedded in LLVM IR.
- Core types: `CBufferMember` (`GlobalVariable*` plus byte offset), `CBufferMapping` (buffer handle plus members), `CBufferMetadata`.
- Main API: `CBufferMetadata::get(Module&, function_ref<bool(Type*)> IsPadding)` returns parsed metadata if present; iterator access exposes collected mappings; `eraseFromModule()` removes metadata.
- Dependencies: LLVM IR types (`Module`, `GlobalVariable`, `NamedMDNode`), `DataLayout`, derived types, `SmallVector`, `optional`.
- Integration role: frontends/passes can recover original cbuffer layout, likely filtering padding via the caller-supplied predicate.
- Study notes: constructor is private and population is hidden, so the authoritative parse logic is out-of-line; visible API suggests metadata is optional and module-local.

## `sources/llvm-project/llvm/include/llvm/Frontend/HLSL/HLSLBinding.h`
- Purpose: represent, analyze, and allocate HLSL/DXIL resource register bindings across resource classes and register spaces.
- Main types: `BindingInfo`, nested `BindingRange`, `RegisterSpace`, `BindingSpaces`; `Binding`; `BoundRegs`; `BindingInfoBuilder`.
- Important APIs: `RegisterSpace::findAvailableBinding`, `BindingSpaces::getOrInsertSpace`, `BindingInfo::findAvailableBinding`, `BindingInfoBuilder::trackBinding`, `calculateBindingInfo`, `takeBoundRegs`, `findOverlapping`, `BoundRegs::findBoundReg`.
- Data model: tracks free binding ranges rather than occupied ranges, separately for SRV/UAV/CBuffer/Sampler spaces. `Binding` carries a generic `Cookie` for caller-owned provenance.
- Dependencies: DXIL ABI enums, `SmallVector`, STL extras/functional helpers, `llvm_unreachable`.
- Integration role: supports both overlap detection and implicit binding assignment for HLSL compilation/root-signature analysis.
- Risks/study notes: unbounded arrays are represented by `UpperBound == ~0U` / `Size == -1`, so boundary logic is sentinel-heavy; `takeBoundRegs` asserts sorted bindings, meaning callers must run `calculateBindingInfo` first.

## `sources/llvm-project/llvm/include/llvm/Frontend/HLSL/HLSLResource.h`
- Purpose: lightweight HLSL resource aliases/constants shared across frontend code.
- Content: re-exports `dxil::ResourceClass` and `dxil::ResourceDimension` into `llvm::hlsl`, plus defines `CBufferRowSizeInBytes = 16`.
- Integration role: establishes a common frontend-facing vocabulary without forcing callers to spell DXIL namespace names directly.
- Study note: intentionally minimal; current comment says direct DXIL ABI enums are used “for now”, implying possible future abstraction changes.

## `sources/llvm-project/llvm/include/llvm/Frontend/HLSL/HLSLRootSignature.h`
- Purpose: in-memory representation of HLSL root-signature elements plus text serialization hooks.
- Core data structures: `Register`, `RootConstants`, `RootDescriptor`, `DescriptorTable`, `DescriptorTableClause`, `StaticSampler`, and `RootElement` (`std::variant` over all element kinds plus `dxbc::RootFlags`).
- Important constants/config: `NumDescriptorsUnbounded`, `DescriptorTableOffsetAppend`; default-initialized sampler/filter/addressing values; version-sensitive `setDefaultFlags` in `RootDescriptor` and `DescriptorTableClause`.
- Dependencies: DXContainer/DXIL ABI enums, `raw_ostream`, `variant`, numeric limits.
- Integration role: gives frontend/runtime code a structured representation close to the HLSL root-signature DSL while remaining serializable.
- Risks/study notes: `DescriptorTable` is modeled indirectly by saying the preceding `NumClauses` elements are its clauses, so element ordering is semantically significant; samplers are invalid in `RootDescriptor`, guarded by `llvm_unreachable`.

## `sources/llvm-project/llvm/include/llvm/Frontend/HLSL/RootSignatureMetadata.h`
- Purpose: convert between HLSL root-signature `RootElement` structures and LLVM metadata / MC DXBC root-signature descriptors.
- Error type: `RootSignatureValidationError` is a dedicated `ErrorInfo` with string message only.
- Builder side: `MetadataBuilder` takes `LLVMContext` plus `ArrayRef<RootElement>` and emits an `MDNode*` root via `BuildRootSignature`, delegating to type-specific `Build*` helpers.
- Parser side: `MetadataParser` consumes `MDNode* Root` and produces `Expected<mcdxbc::RootSignatureDesc>` for a requested version; it has specialized parse helpers for each element kind plus `validateRootSignature`.
- Important enum: `RootSignatureElementKind` encodes metadata tags for flags/constants/SRV/UAV/CBV/descriptor tables/static samplers.
- Dependencies: IR metadata/constants, `DXContainerRootSignature`, HLSL root-signature structures, LLVM `Error`.
- Integration role: this is the bridge between IR-level metadata persistence and downstream DXBC/DXIL root-signature consumption.
- Risks/study notes: validation is separate from parsing, so malformed-but-parseable metadata remains a concern path; version-sensitive semantics are caller-controlled through `ParseRootSignature(uint32_t Version)`.

## `sources/llvm-project/llvm/include/llvm/Frontend/HLSL/RootSignatureValidations.h`
- Purpose: validation helper declarations for individual HLSL root-signature fields and derived range computations.
- Exposed checks: flags, version, register values/spaces, descriptor/range/static-sampler flags, descriptor counts, LOD/anisotropy, overflowed offsets, and range-bound computation.
- Dependencies: `IntervalMap`, HLSL root-signature definitions, DXBC/DXIL enums.
- Integration role: likely shared by metadata parsing/serialization and other frontend validation stages to centralize policy.
- Study note: all logic is declared, not defined, here; visible API shows validation is mostly boolean-returning with explicit helpers for overflow/range arithmetic.

## `sources/llvm-project/llvm/include/llvm/Frontend/Offloading/OffloadWrapper.h`
- Purpose: declares IR-wrapping helpers that embed device binaries/images into a host `Module` and emit runtime registration glue.
- Main APIs: `wrapOpenMPBinaries`, `wrapCudaBinary`, `wrapHIPBinary`, `wrapSYCLBinaries`.
- Shared configuration: `EntryArrayTy` is a pair of globals for `__start`/`__stop` offload-entry arrays; wrappers accept optional suffixes and mode-specific flags like `Relocatable` or `EmitSurfacesAndTextures`.
- SYCL-specific config: `SYCLJITOptions` carries compile and link options for runtime JIT scenarios.
- Dependencies: LLVM IR `Module`, `ArrayRef`, `Error`.
- Integration role: this is the frontend/offloading bridge from raw bundled images to host-side runtime-visible globals and constructors.
- Study notes: comments distinguish OpenMP multi-image input from CUDA/HIP single-fatbinary input; emitted runtime registration details are out-of-line.

## `sources/llvm-project/llvm/include/llvm/Frontend/Offloading/PropertySet.h`
- Purpose: common typed representation for offloading property registries plus JSON import/export helpers.
- Data model: `PropertyValue = variant<uint32_t, ByteArray>`, `PropertySet = map<string, PropertyValue>`, `PropertySetRegistry = map<string, PropertySet>`.
- Main APIs: `writePropertiesToJSON` and `readPropertiesFromJSON`.
- Dependencies: `SmallVector`, `Error`, `MemoryBufferRef`, STL `map`/`variant`.
- Integration role: standardized metadata interchange for offloading tools/components that need structured per-image or per-feature property payloads.
- Risks/study notes: the file snippet has no include guard, so consumers rely on surrounding build context or this being the complete upstream header; JSON schema details are not visible here.

## `sources/llvm-project/llvm/include/llvm/Frontend/Offloading/Utility.h`
- Purpose: central utility header for offloading entry records, section emission, image containerization, and some target-specific helpers.
- Core runtime ABI: `EntryTy` describes one offloading registration record; `OffloadEntryKindFlag` encodes CUDA/HIP global/kernel/surface/texture/extern/constant metadata.
- Host IR helpers: `getEntryTy`, `getOffloadEntrySection`, `emitOffloadingEntry`, `getOffloadingEntryInitializer`, `getOffloadEntryArray`.
- AMDGPU utilities: compatibility test `isImageCompatibleWithEnv`, metadata struct `AMDGPUKernelMetaData`, and ELF metadata extraction `getAMDGPUMetaDataFromImage`.
- Containerization: `containerizeImage` wraps raw images into `OffloadBinary`; Intel helper `containerizeOpenMPSPIRVImage` specializes this for OpenMP SPIR-V.
- SYCL symbol table: packed binary format is documented by `SymbolTableHeader`/`SymbolTableEntry`, with `writeSymbolTable` and template `forEachSymbol`.
- Dependencies: LLVM IR, offload-binary object support, memory buffers, triples, `MapVector`, `StringMap`, `Error`.
- Risks/study notes: `EntryTy` carries explicit versioning and reserved bytes for runtime compatibility; SYCL symbol parsing uses raw `reinterpret_cast` over serialized blobs, so buffer integrity assumptions are important.

## `sources/llvm-project/llvm/include/llvm/Frontend/OpenACC/ACC.td`
- Purpose: full OpenACC 3.3 directive/clause specification in TableGen, built on `DirectiveBase.td`.
- Language config: `def OpenACC : DirectiveLanguage` sets namespace `llvm::acc`, directive/clause enum prefixes `ACCD_`/`ACCC_`, bitmask-enum support, and flang base class `AccClause`.
- Clause definitions: extensive `Clause` records describe spellings, flang AST class bindings, optional values, enum-valued clauses like `ACCC_Default`, special parser prefixes (`vector(length: ...)`, `worker(num: ...)`), and default/unknown cases.
- Directive definitions: `Directive` records encode allowed/required/mutually-exclusive clauses, directive association/category, and leaf composition for combined directives like `ACC_KernelsLoop`, `ACC_ParallelLoop`, `ACC_SerialLoop`.
- Versioning: `VersionedClause` is used throughout to constrain clause availability, e.g. some clauses gated at version 32 or 34.
- Integration role: source of truth for generated OpenACC enums/helpers used by LLVM-side consumers and likely clang/flang integration.
- Risks/study notes: comments embed spec references and some semantic constraints; combined directives rely on leaf-construct composition instead of duplicating association logic manually.

## `sources/llvm-project/llvm/include/llvm/Frontend/OpenACC/CMakeLists.txt`
- Purpose: TableGen build rules for OpenACC directive support.
- Build steps: sets `LLVM_TARGET_DEFINITIONS` to `ACC.td`, generates `ACC.h.inc` via `--gen-directive-decl`, generates `ACC.inc` via `--gen-directive-impl`, and publishes target `acc_gen`.
- Integration role: connects the OpenACC TableGen schema to generated headers/implementation fragments consumed elsewhere.

## `sources/llvm-project/llvm/include/llvm/Frontend/OpenMP/CMakeLists.txt`
- Purpose: TableGen build rules for OpenMP directive support.
- Build steps: analogous to OpenACC; uses `OMP.td`, generates `OMP.h.inc` and `OMP.inc`, and exports target `omp_gen`.
- Integration role: enables generated directive metadata for LLVM OpenMP frontend/common code.

## `sources/llvm-project/llvm/include/llvm/Frontend/OpenMP/ClauseT.h`
- Purpose: large generic template library modeling OpenMP clauses in a frontend-neutral, spec-shaped form suitable for clang/flang/shared IR use.
- Structural convention: each clause type declares one of `EmptyTrait`, `WrapperTrait`, `TupleTrait`, `UnionTrait`, or `IncompleteTrait`; generic `operator==` overloads dispatch based on those traits.
- Foundational types: object abstraction `ObjectT`, various common spec concepts in `tomp::type` (`StylizedInstanceT`, `DefinedOperatorT`, iterators, mappers, reduction identifiers, memory order, dependence types, etc.).
- Clause coverage: dozens of clause templates under `tomp::clause`, including complete forms (`MapT`, `ScheduleT`, `ReductionT`, `DeviceT`, etc.) and explicit placeholders for incomplete 6.0-era clauses (`ApplyT`, `InteropT`, `MemscopeT`, etc.).
- Aggregation: `EmptyClausesT`, `IncompleteClausesT`, `TupleClausesT`, `UnionClausesT`, `WrapperClausesT`, and `ExtensionClausesT` are merged into `UnionOfAllClausesT`; `ClauseT` wraps the resulting variant with an `llvm::omp::Clause id`; `DirectiveWithClauses` pairs a directive ID with a clause list.
- Dependencies: generated `OMP.h`, LLVM ADTs, `raw_ostream`, `ErrorHandling`, `optional`, `tuple`, `variant`, traits utilities.
- Integration role: this is a shared semantic container layer, not parser code. Frontends instantiate it with their own `Type`, `Id`, and `Expr` representations, plus optional extra clause variants.
- Risks/study notes: many placeholders are intentionally incomplete, so consumers must not assume full OpenMP 6.0 semantic coverage; macro-based enum-conversion helpers are convenient but easy to misuse because mappings are space-separated, not comma-separated.
