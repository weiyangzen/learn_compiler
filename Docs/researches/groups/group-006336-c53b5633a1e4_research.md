## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/LinkGraphLinkingLayer.cpp`
- Purpose: ORC layer that takes `jitlink::LinkGraph` objects through JITLink, wires them to `MaterializationResponsibility`, plugin callbacks, symbol lookup, dependency tracking, and finalized allocation ownership.
- Important symbols/config: `LinkGraphLinkingLayer::JITLinkCtx` is the core bridge to `JITLinkContext`; `getJITSymbolPtrForSymbol` adjusts ARM/Thumb callable symbol addresses; `calculateDepGroups` builds `SymbolDepGroup`s from block/symbol dependencies using `BlockDepInfo`, `GraphTraits`, and SCC condensation.
- Dependencies: Uses `JITLinkMemoryManager`, `ExecutionSession`, `MaterializationResponsibility`, `JITDylib` link order, `jitlink` symbols/blocks/edges, and plugin hooks (`notifyMaterializing`, `modifyPassConfig`, `notifyEmitted`, resource notifications).
- Integration role: `emit` builds a `JITLinkCtx`, runs plugin materialization hooks, and calls `link`. During linking it claims weak/common symbols, marks responsibility symbols live, validates resolved symbol sets against `MR->getSymbols()`, registers symbol dependence groups, and records/deallocates finalized memory by `ResourceKey`.
- Risks: symbol validation is strict and will hard-fail on missing or extra definitions; `AutoClaimObjectSymbols` can expand the materialization interface mid-flight; dependency grouping logic is subtle and depends on block/SCC correctness; `handleTransferResources` notes `DenseMap` growth can invalidate references; ARM Thumb address LSB manipulation assumes callable/thumb invariants.
- Study notes: read `notifyResolved`, `modifyPassConfig`, and `calculateDepGroups` together; the file’s main value is not raw linking but post-link ORC bookkeeping and precise dependency emission for resource tracking.

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/LoadLinkableFile.cpp`
- Purpose: small loader that opens a path, identifies file kind, and returns either a relocatable object or archive buffer compatible with the target triple.
- Important symbols/config: `loadLinkableFile`, `LinkableFileKind`, `LoadArchives`; `IdentifierOverride` controls the memory buffer identifier; `RequireFormat` enforces `Triple` object format when specified.
- Dependencies: `sys::fs` file APIs, `MemoryBuffer`, `identify_magic`, and Mach-O-specific helpers from `MachO.h` for relocatable-object and universal-binary handling.
- Integration role: front door for consumers that need a uniform “load me if this is linkable for this target” API across COFF/ELF/Mach-O/XCOFF.
- Risks: `checkCOFFRelocatableObject`, `checkXCOFFRelocatableObject`, and `checkELFRelocatableObject` are TODO stubs and currently do not validate architecture compatibility; archive-vs-object policy is entirely driven by `LoadArchives`, so callers must set it correctly.
- Study notes: most logic is dispatch/error shaping, not parsing; Mach-O is the only format here with real extra handling due to universal binaries.

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/LookupAndRecordAddrs.cpp`
- Purpose: utility that performs a symbol lookup and writes resolved `ExecutorAddr`s directly into caller-provided storage.
- Important symbols/config: async overload taking `unique_function<void(Error)> OnRecorded`; sync overload wrapping it with `std::promise<MSVCPError>` and `future`; `SymbolState::Ready` is required before addresses are written.
- Dependencies: `ExecutionSession::lookup`, `SymbolLookupSet`, `SymbolMap`, `NoDependenciesToRegister`.
- Integration role: convenience helper for runtime/bootstrap code that needs a batch of addresses populated without manually unpacking a `SymbolMap`.
- Risks: writes default `ExecutorAddr()` for missing weak results, so callers must distinguish “not found” from a real zero address by contract; synchronous wrapper blocks on the future.
- Study notes: simple adapter layer; the key behavior is “batch lookup plus out-parameter recording,” not any extra dependency registration.

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/MachO.cpp`
- Purpose: Mach-O format utilities for validating relocatable objects, extracting slices from universal binaries, force-loading archive members, and reading dylib/TAPI symbol interfaces.
- Important symbols/config: `checkMachORelocatableObject`, `loadMachORelocatableObject`, `loadLinkableSliceFromMachOUniversalBinary`, `getMachOSliceRangeForTriple`, `ForceLoadMachOArchiveMembers`, `standardMachOFallbackArchs`, `getDylibInterface`.
- Dependencies: Mach-O binary headers, `object::MachOUniversalBinary`, `object::MachOObjectFile`, `object::TapiUniversal`, archive/object abstractions, and ORC library generators/layers.
- Integration role: provides the Mach-O-specific half of ORC’s object/archive loading and platform library introspection, including multi-arch slice selection and ObjC/Swift-aware archive member filtering.
- Risks: compatibility checks mainly compare architecture and object type, not broader ABI constraints; universal binary fallback matching depends on CPU type/subtype selection policy; ObjC-only archive loading relies on section-name heuristics.
- Study notes: the archive-member predicate is worth studying if you need Apple runtime behavior; the dylib/TAPI interface functions are symbol-surface extraction helpers, not linkers.

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/MachOPlatform.cpp`
- Purpose: large Mach-O platform support layer for ORC, handling platform bootstrap, Mach-O header synthesis, runtime symbol aliasing, initializer propagation, ObjC/Swift metadata registration, TLV fixes, symbol-table registration, and platform-section/unwind registration.
- Important symbols/config: `MachOPlatform::Create`, `setupJITDylib`, `MachOPlatformPlugin::modifyPassConfig`, bootstrap-only `MachOPlatformCompleteBootstrapMaterializationUnit`, `HeaderOptions`/`BuildVersionOpts`, `ObjCImageInfoFlags`, `MachOHeaderStartSymbol`, runtime wrapper-call addresses like `RegisterJITDylib`, `RegisterObjectSymbolTable`, `RegisterObjectPlatformSections`, `CreatePThreadKey`.
- Dependencies: ORC `ObjectLinkingLayer`, JITLink Mach-O edge kinds and sections, EH-frame support, wrapper-function call serialization (`SPS*` traits), Mach-O header builder, runtime archive generator, `ExecutionSession` dispatch handlers, and platform runtime symbols.
- Integration role: this is the Darwin-specific policy engine layered on top of generic object linking. It injects link passes, maintains JITDylib header/handle mappings, exposes runtime services (`rt_pushInitializers`, `rt_pushSymbols`), and registers object metadata with the ORC runtime.
- Risks: bootstrap phase is concurrency-sensitive and explicitly guarded by `ActiveGraphs`/`CV`; several behaviors depend on section-name conventions; ObjC image-info merging has policy-driven lossy normalization; TLV rewriting mutates content and edges in place; many paths assume only `aarch64` and `x86_64`.
- Study notes: read in this order: `Create` bootstrap comments, `MachOPlatformPlugin::modifyPassConfig`, `registerObjectPlatformSections`, then ObjC helpers; this file is mostly orchestration and runtime contract enforcement rather than plain file-format code.

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Mangling.cpp`
- Purpose: name mangling and IR-to-symbol-table mapping utilities for ORC.
- Important symbols/config: `MangleAndInterner` mangles via `Mangler::getNameWithPrefix` and interns into the session; `IRSymbolMapper::add` filters IR globals and populates `SymbolFlagsMap` plus optional `SymbolNameToDefinitionMap`.
- Dependencies: `ExecutionSession`, `DataLayout`, LLVM IR `GlobalValue`/`GlobalVariable`, `JITSymbolFlags::fromGlobalValue`.
- Integration role: converts LLVM IR global definitions into ORC symbol identities before materialization, including emulated TLS support.
- Risks: emulated TLS handling only triggers when `ManglingOptions::EmulatedTLS` is set; thread-local globals may yield both `__emutls_v.*` and `__emutls_t.*`; zero-initializer checks are intentionally narrow and rely on IR constant kinds.
- Study notes: the main branch split is “ordinary symbol” vs “emulated TLS symbol family”; this is small but foundational for correct ORC symbol naming.

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/MapperJITLinkMemoryManager.cpp`
- Purpose: `JITLinkMemoryManager` implementation that delegates actual reservation/initialization/deinitialization to a lower-level `MemoryMapper`.
- Important symbols/config: `MapperJITLinkMemoryManager::InFlightAlloc`, `allocate`, `deallocate`, `ReservationUnits`, `AvailableMemory`, `UsedMemory`; layout is computed through `jitlink::BasicLayout`.
- Dependencies: JITLink `BasicLayout`, `LinkGraph` allocation actions, `MemoryMapper` reserve/prepare/initialize/deinitialize interface.
- Integration role: converts JITLink segment layout requirements into mapper reservations, reuses leftover reserved ranges, and turns finalized allocations back into releasable/freeable units.
- Risks: manual `Mutex.lock()`/`unlock()` style makes error paths easy to reason about carefully; reuse logic depends on address-range bookkeeping in `AvailableMemory`/`UsedMemory`; failure after reservation but before full apply/finalize can strand reserved space until deallocation paths run.
- Study notes: the important split is reserve-time vs finalize-time: `allocate` prepares working memory and `InFlightAlloc::finalize` hands allocation actions to the mapper for final activation.

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/MemoryMapper.cpp`
- Purpose: platform-aware memory mapping backends for ORC, including in-process mapping and cross-process shared-memory mapping.
- Important symbols/config: abstract `MemoryMapper`; `InProcessMemoryMapper::{reserve,prepare,initialize,deinitialize,release}`; `SharedMemoryMapper::{reserve,prepare,initialize,deinitialize,release}`; `MemoryMapper::AllocInfo` carries segments plus allocation/finalization actions.
- Dependencies: host OS VM APIs (`mmap`/`shm_open`/`munmap`, Windows mapping APIs, z/OS shared memory APIs), `sys::Memory`, `ExecutorProcessControl`, ORC runtime bridge SPS service signatures, allocation/deallocation action runners.
- Integration role: lowest-level executable-memory lifecycle component used beneath `MapperJITLinkMemoryManager`, either directly in-process or through remote executor shared-memory services.
- Risks: heavy platform branching; remote shared-memory reservation/initialization combines local and remote failure modes; `SharedMemoryMapper` uses raw reservation maps keyed by remote base addresses; destructor cleanup is best-effort and platform-specific; in-process deinitialization resets protections for reuse, not release.
- Study notes: compare `InProcessMemoryMapper` and `SharedMemoryMapper` method-for-method; they implement the same contract with different transport and OS mechanics.

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/ObjectFileInterface.cpp`
- Purpose: derive a `MaterializationUnit::Interface` from an object file by enumerating exported/defined symbols and detecting initializer sections.
- Important symbols/config: `getObjectFileInterface`, per-format helpers `getMachOObjectFileSymbolInfo`, `getELFObjectFileSymbolInfo`, `getCOFFObjectFileSymbolInfo`, `getXCOFFObjectFileSymbolInfo`, `getGenericObjectFileSymbolInfo`, plus `addInitSymbol`.
- Dependencies: LLVM object-file readers for Mach-O/ELF/COFF/XCOFF, ORC shared object-format helpers such as `isMachOInitializerSection`, `isELFInitializerSection`, `isCOFFInitializerSection`, and `JITSymbolFlags::fromObjectSymbol`.
- Integration role: lets ORC understand what symbols/materialization side effects an object file provides before actually linking it.
- Risks: format policies differ materially: Mach-O strips `Exported` for linker-private `l*` names, ELF maps `STB_GNU_UNIQUE` to weak, COFF infers weakness from COMDAT selection; XCOFF initializer detection is explicitly TODO.
- Study notes: the synthetic init symbol is key: it marks “materialization has side effects” even when no ordinary symbol directly represents static initialization.

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/ObjectLinkingLayer.cpp`
- Purpose: ORC object layer backed by JITLink that converts raw object buffers into `LinkGraph`s and forwards them into graph-based emission.
- Important symbols/config: `ObjectLinkingLayer::emit`, `jitlink::createLinkGraphFromObject`, `ObjectLinkingLayer::ID`.
- Dependencies: `MemoryBuffer`, JITLink object-to-graph builder, underlying `emit(R, G, O)` overload.
- Integration role: thin adapter from object-file materialization to graph-linking materialization.
- Risks: no recovery beyond error reporting and `failMaterialization` if graph creation fails.
- Study notes: extremely small; most behavior lives in the linked graph layer below it.

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/ObjectTransformLayer.cpp`
- Purpose: object-layer decorator that optionally transforms `MemoryBuffer` objects before passing them to a base object layer.
- Important symbols/config: `ObjectTransformLayer`, `TransformFunction Transform`, `emit`, `ObjectTransformLayer::ID`.
- Dependencies: base `ObjectLayer`, `ExecutionSession`, `MemoryBuffer`.
- Integration role: insertion point for object rewriting, dumping, caching, instrumentation, or post-codegen mutation before final linking.
- Risks: transform failure directly fails materialization; transformation ownership is move-based, so implementations must either return a replacement buffer or a precise error.
- Study notes: conceptually mirrors ORC IR transform layers, but at object-buffer granularity.

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/OrcABISupport.cpp`
- Purpose: ABI-specific machine-code emitters for ORC trampolines, indirect stubs, and lazy-call resolver entrypoints across multiple architectures.
- Important symbols/config: `stubAndPointerRangesOk`; per-ABI writers like `OrcAArch64::writeResolverCode`, `OrcX86_64_*::writeTrampolines`, `OrcI386`, `OrcMips32_Base`, `OrcMips64`, `OrcRiscv64`, `OrcLoongArch64`; constants such as `StubSize`, `PointerSize`, and maximum stub-to-pointer displacement.
- Dependencies: `ExecutorAddr`, ABI trait classes from `OrcABISupport.h`, raw instruction encodings, alignment helpers, debug logging.
- Integration role: generates the executable glue that powers lazy compilation and indirect-call patching in ORC.
- Risks: architecture code is literal instruction encoding with hardcoded offsets; any mismatch in calling convention, save/restore set, displacement calculation, or endianness handling is catastrophic; multiple functions assert address-range constraints rather than recovering.
- Study notes: each target follows the same three jobs: resolver code, trampoline block, indirect stubs block. Compare architectures structurally rather than instruction-by-instruction first.

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/OrcV2CBindings.cpp`
- Purpose: C API bindings for ORC v2 and LLJIT, including handle wrapping/unwrapping, enum/flag translation, custom materialization units/generators, lookup APIs, layer configuration, and LLJIT construction helpers.
- Important symbols/config: `DEFINE_SIMPLE_CONVERSION_FUNCTIONS`, `OrcCAPIMaterializationUnit`, `CAPIDefinitionGenerator`, translation helpers (`toJITSymbolFlags`, `fromJITSymbolFlags`, `toLookupKind`, `toSymbolLookupFlags`, etc.), and a large surface of `LLVMOrc*` exported functions.
- Dependencies: C headers (`llvm-c/Orc.h`, `llvm-c/LLJIT.h`, etc.), ORC C++ APIs, LLJIT, object layers, RTDyld layers, `SectionMemoryManager`, symbol pools, resource trackers, thread-safe IR wrappers.
- Integration role: stable bridge exposing major ORC session/JIT/layer/materialization operations to C callers and foreign-language bindings.
- Risks: lifetime transfer is delicate and mostly manual (`release`, `Retain`, `ResourceTrackerSP`, raw pointers in callbacks); several APIs depend on client callbacks obeying ownership/reset conventions; there is one clearly unreachable trailing `return nullptr;` after constructing an RTDyld layer creator path.
- Study notes: the file is mostly ownership and translation policy. Focus on wrapper classes plus `LLVMOrcMaterializationResponsibility*`, `LLVMOrcExecutionSessionLookup`, and LLJIT builder/object-layer creation functions to understand the binding contract.
