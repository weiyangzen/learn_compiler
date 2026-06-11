## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/ExecutionEngine.h`
- Purpose: top-level abstract API for LLVM execution backends (interpreter / JIT / MCJIT) plus `EngineBuilder`. Important symbols are `ExecutionEngineState` for global-name/address maps, `ExecutionEngine` for module management, symbol lookup, codegen/finalization hooks, and `EngineBuilder` for target / memory-manager / resolver selection.
- Dependencies / integration: ties IR (`Module`, `Function`, `GlobalValue`, `DataLayout`) to target codegen (`TargetMachine`, `TargetOptions`) and object ingestion (`ObjectFile`, `Archive`). Risks and study notes: ownership is subtle (`removeModule` explicitly calls out “stealth ownership transfer”), many APIs are deprecated in favor of address-based lookups, `DataLayout` is context-sensitive, and thread-safety is partial (`lock` plus comments about lazy compilation hazards).

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/GenericValue.h`
- Purpose: runtime value container used by the interpreter / legacy execution APIs. Important symbols are `GenericValue`, `PointerTy`, and helpers `PTOGV` / `GVTOP`.
- Dependencies / integration: stores scalars in a union, integers / long doubles in `APInt`, and aggregates as `std::vector<GenericValue>`, making it the operand/result currency for `runFunction`. Risks and study notes: layout is manual and lightly typed, aggregate / scalar fields can diverge, and comments indicate zero-init is important to avoid stale garbage.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Interpreter.h`
- Purpose: link-forcing shim for the interpreter on platforms where the linker might otherwise discard it. Important symbols are `LLVMLinkInInterpreter` and the anonymous-namespace `ForceInterpreterLinking` static.
- Dependencies / integration: includes `ExecutionEngine.h` and triggers a C ABI symbol at static-init time. Risks and study notes: behavior is side-effect driven and global; it exists for link semantics rather than runtime logic.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITEventListener.h`
- Purpose: callback interface for JIT load/unload notifications, mainly for debuggers and profilers. Important symbols are `JITEventListener`, `notifyObjectLoaded`, `notifyFreeingObject`, and factory methods for GDB / Intel JIT / OProfile / perf listeners.
- Dependencies / integration: consumes `RuntimeDyld::LoadedObjectInfo`, `object::ObjectFile`, and build-time config macros like `LLVM_USE_INTEL_JITEVENTS`. Risks and study notes: most factories are compile-time gated and may return `nullptr`; the interface is intentionally sparse and object-granular rather than function-granular.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/COFF.h`
- Purpose: generic COFF frontend for JITLink. Important symbols are `createLinkGraphFromCOFFObject`, `link_COFF`, and `GetImageBaseSymbol`.
- Dependencies / integration: converts a COFF relocatable object into a `LinkGraph` and dispatches linking through `JITLinkContext`; `GetImageBaseSymbol` caches `__ImageBase` lookup. Risks and study notes: graph lifetime depends on caller-owned `MemoryBufferRef`, and cached symbol lookup must be reset if graph state changes.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/COFF_x86_64.h`
- Purpose: COFF/x86-64 specialization hooks. Important symbols are `createLinkGraphFromCOFFObject_x86_64`, `link_COFF_x86_64`, and `getCOFFX86RelocationKindName`.
- Dependencies / integration: sits on top of generic `JITLink.h` but exposes x86-64-specific parsing/linking and relocation-name reporting. Risks and study notes: this header is API-only; actual relocation semantics live elsewhere.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/DWARFRecordSectionSplitter.h`
- Purpose: pass that splits DWARF-record sections into one block per record header. Important symbols are `DWARFRecordSectionSplitter::operator()` and `processBlock`.
- Dependencies / integration: operates on `LinkGraph` / `Block` and is meant to run before consumers that want record-granular EH/DWARF processing. Risks and study notes: header warns EH-frame use is unsafe without the companion edge fixer because FDE-to-CIE edges are not added here.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/EHFrameSupport.h`
- Purpose: utilities for eh-frame inspection and section discovery. Important symbols are `EHFrameCFIBlockInspector` and `getEHFrameSection`.
- Dependencies / integration: assumes prior graph normalization by the DWARF splitter and EH-frame edge-fixer; `FromEdgeScan` classifies CIE vs FDE purely by outgoing-edge count/order. Risks and study notes: the API is assertion-heavy and invalid if blocks are modified after parsing.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/ELF.h`
- Purpose: generic ELF frontend for JITLink. Important symbols are `createLinkGraphFromELFObject` and `link_ELF`.
- Dependencies / integration: mirrors the COFF/MachO/XCOFF generic layer, turning relocatable ELF into `LinkGraph` plus default target-policy linking. Risks and study notes: object-buffer lifetime remains external.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/ELF_aarch32.h`
- Purpose: ELF/arm-thumb target entry points. Important symbols are `createLinkGraphFromELFObject_aarch32` and `link_ELF_aarch32`.
- Dependencies / integration: includes the shared `aarch32.h` relocation / stub utility layer. Risks and study notes: header only exposes the target hook points; ARM/Thumb fixup complexity is delegated to the utility header.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/ELF_aarch64.h`
- Purpose: ELF/aarch64 target entry points. Important symbols are `createLinkGraphFromELFObject_aarch64` and `link_ELF_aarch64`.
- Dependencies / integration: pairs generic ELF object ingestion with aarch64-specific relocation / GOT / stub behavior supplied elsewhere. Risks and study notes: API is thin; study with `aarch64.h` for actual semantics.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/ELF_hexagon.h`
- Purpose: ELF/Hexagon target entry points. Important symbols are `createLinkGraphFromELFObject_hexagon` and `link_ELF_hexagon`.
- Dependencies / integration: relies on the shared graph model plus Hexagon relocation logic defined in `hexagon.h`. Risks and study notes: no inline behavior here; actual instruction encoding rules are elsewhere.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/ELF_loongarch.h`
- Purpose: ELF/LoongArch target entry points plus a relaxation-pass factory. Important symbols are `createLinkGraphFromELFObject_loongarch`, `link_ELF_loongarch`, and `createRelaxationPass_ELF_loongarch`.
- Dependencies / integration: integrates target parsing/linking with post-allocation linker relaxation support. Risks and study notes: relaxation is explicit and optional, so pipeline ordering matters.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/ELF_ppc64.h`
- Purpose: ELF/ppc64 and ppc64le target entry points. Important symbols are `createLinkGraphFromELFObject_ppc64`, `createLinkGraphFromELFObject_ppc64le`, `link_ELF_ppc64`, and `link_ELF_ppc64le`.
- Dependencies / integration: exposes both endian variants; comments warn big-endian support is not tested. Risks and study notes: endianness materially changes relocation encoding, so the warning is operationally significant.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/ELF_riscv.h`
- Purpose: ELF/RISC-V target entry points plus relaxation-pass factory. Important symbols are `createLinkGraphFromELFObject_riscv`, `link_ELF_riscv`, and `createRelaxationPass_ELF_riscv`.
- Dependencies / integration: similar role to LoongArch, with explicit relaxation support as part of the linker pipeline. Risks and study notes: correctness depends on pass placement after allocation.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/ELF_systemz.h`
- Purpose: ELF/SystemZ target entry points. Important symbols are `createLinkGraphFromELFObject_systemz` and `link_ELF_systemz`.
- Dependencies / integration: provides target-specific parser/linker hooks atop the shared graph API. Risks and study notes: no inline relocation rules here.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/ELF_x86.h`
- Purpose: ELF/x86 target entry points. Important symbols are `createLinkGraphFromELFObject_x86` and `link_ELF_x86`.
- Dependencies / integration: binds generic ELF ingestion to 32-bit x86 JITLink backend logic. Risks and study notes: semantics are deferred to implementation files.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/ELF_x86_64.h`
- Purpose: ELF/x86-64 target entry points. Important symbols are `createLinkGraphFromELFObject_x86_64` and `link_ELF_x86_64`.
- Dependencies / integration: standard target hook pair for the x86-64 ELF backend. Risks and study notes: header is declarative only.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/JITLink.h`
- Purpose: core JITLink object model and pass pipeline. Important symbols are `JITLinkError`, `Edge`, `Addressable`, `Block`, `Symbol`, `Section`, `LinkGraph`, `BlockAddressMap`, `SymbolAddressMap`, `PassConfiguration`, `JITLinkContext`, and top-level `createLinkGraphFromObject` / `link`.
- Dependencies / integration: this is the central ABI between object parsers, target fixup logic, passes, symbol resolution, and memory managers; it uses ORC address/symbol types, graph-owned allocation, and a staged pipeline from pre-prune through post-fixup. Risks and study notes: many invariants are enforced only by asserts, lifetime is graph-owned and pointer-heavy, `splitBlock` can invalidate incoming-edge assumptions, and mutability/final-address phases are explicit and easy to misuse.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/JITLinkDylib.h`
- Purpose: minimal name-bearing type representing a JITLink linkage domain. Important symbol is `JITLinkDylib`.
- Dependencies / integration: used by `JITLinkContext` and memory-manager APIs to tag allocations/lookups with a dylib-like namespace. Risks and study notes: this header intentionally carries no resolution logic; it is an identity object only.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/JITLinkMemoryManager.h`
- Purpose: abstract memory-allocation/finalization API for JITLink plus helper implementations. Important symbols are `JITLinkMemoryManager`, `FinalizedAlloc`, `InFlightAlloc`, `BasicLayout`, `SimpleSegmentAlloc`, and `InProcessMemoryManager`.
- Dependencies / integration: connects `LinkGraph` section/group layout to executor memory, working memory, finalization callbacks, and deallocation actions; `BasicLayout` groups by memory protection/lifetime, while `InProcessMemoryManager` provides a concrete host-process allocator. Risks and study notes: async lifecycle is central, `FinalizedAlloc` must be explicitly deallocated, working-memory / executor-memory duality is easy to get wrong, and thread safety is required of implementations.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/MachO.h`
- Purpose: generic Mach-O frontend and helpers. Important symbols are `createLinkGraphFromMachOObject`, `link_MachO`, `getMachODefaultRWDataSection`, `getMachODefaultTextSection`, and `getOrCreateLocalMachOHeader`.
- Dependencies / integration: pulls in Mach-O object-format constants from ORC shared headers and provides convenience section creation with standard names/protections. Risks and study notes: helper functions mutate graphs by creating sections on demand, so callers need to account for side effects.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/MachO_arm64.h`
- Purpose: Mach-O/arm64 target entry points and EH-frame pass factories. Important symbols are `createLinkGraphFromMachOObject_arm64`, `link_MachO_arm64`, `createEHFrameSplitterPass_MachO_arm64`, and `createEHFrameEdgeFixerPass_MachO_arm64`.
- Dependencies / integration: documents default-pass insertion behavior for mark-live and GOT/stub construction when caller does not preconfigure passes. Risks and study notes: if a client overrides pass config, it becomes responsible for correctness-critical liveness and indirection setup.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/MachO_x86_64.h`
- Purpose: Mach-O/x86-64 target entry points and EH-frame pass factories. Important symbols are `createLinkGraphFromMachOObject_x86_64`, `link_MachO_x86_64`, `createEHFrameSplitterPass_MachO_x86_64`, and `createEHFrameEdgeFixerPass_MachO_x86_64`.
- Dependencies / integration: same pipeline contract as Mach-O arm64, with default passes inserted only when caller leaves the relevant lists empty. Risks and study notes: these pass-selection semantics are part of the public contract, not just implementation detail.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/TableManager.h`
- Purpose: CRTP helper for lazily built linker tables like GOT/PLT. Important symbol is template `TableManager<TableManagerImplT>`.
- Dependencies / integration: uses `DenseMap<SymbolStringPtr, Symbol*>` to memoize per-target entries and expects derived classes to provide `createEntry` and `getSectionName`. Risks and study notes: only named targets are supported, pre-existing entries must be registered manually, and the header contains a typo in comment text (`getEntyrForTarget`) but API spelling is correct.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/XCOFF.h`
- Purpose: generic XCOFF frontend for JITLink. Important symbols are `createLinkGraphFromXCOFFObject` and `link_XCOFF`.
- Dependencies / integration: same role as the generic ELF/COFF/MachO facades. Risks and study notes: declarative only.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/XCOFF_ppc64.h`
- Purpose: XCOFF/ppc64 target entry points. Important symbols are `createLinkGraphFromXCOFFObject_ppc64` and `link_XCOFF_ppc64`.
- Dependencies / integration: provides ppc64-specific XCOFF parser/linker hook layer on top of JITLink. Risks and study notes: details of TOC/call stubs are not here; study with `ppc64.h`.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/aarch32.h`
- Purpose: shared AArch32/Thumb relocation, fixup, GOT, and stub utilities. Important symbols are `EdgeKind_aarch32`, `TargetFlags_aarch32`, `ArmConfig`, `FixupInfo*`, `readAddend*`, `applyFixup*`, `GOTBuilder`, `StubsManager_prev7`, and `StubsManager_v7`.
- Dependencies / integration: extends generic `Edge` kinds with ARM/Thumb-specific relocations, decodes encoded addends from instruction bits, and builds indirection / interworking stubs through `visitExistingEdges` passes. Risks and study notes: correctness depends on CPU-arch-derived config, Arm vs Thumb opcode validation, and instruction-set-state switching; the target flag bit budget is tiny (`TargetFlagsType` is 1 bit here).

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/aarch64.h`
- Purpose: shared AArch64 relocation definitions plus substantial inline fixup and GOT/PLT/pointer-auth support. Important symbols are `EdgeKind_aarch64`, instruction classifiers (`isADR`, `isLoadStoreImm12`, etc.), `applyFixup`, pointer/stub creators, `GOTTableManager`, `PLTTableManager`, and pointer-auth lowering helpers.
- Dependencies / integration: directly patches little-endian instruction/data fields in block working memory, creates anonymous pointer blocks and branch stubs, and supports deferred handling of `Pointer64Authenticated` via special passes and allocation actions. Risks and study notes: many relocation kinds assert on exact raw instruction forms, alignment/range checks are pervasive, GOT section creation currently uses `Read|Exec` here, and authenticated pointers are invalid unless lowered before fixup.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/hexagon.h`
- Purpose: shared Hexagon relocation definitions and inline fixup logic. Important symbols are `EdgeKind_hexagon`, bit-spreading helper `applyMask`, mask lookup helpers (`findMaskR6/R8/R11/R16`), and `applyFixup`.
- Dependencies / integration: patches instruction encodings using relocation-specific masks and supports duplex-instruction special cases. Risks and study notes: several relocations depend on runtime instruction-shape recognition; unsupported instruction forms produce `JITLinkError` rather than silent fallback.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/loongarch.h`
- Purpose: shared LoongArch relocations, inline GOT/PLT helpers, and relaxation-related edge definitions. Important symbols are `EdgeKind_loongarch`, pointer/stub creators, `GOTTableManager`, and `PLTTableManager`.
- Dependencies / integration: models both 32-bit and 64-bit pointer cases, page-relative relocations, multi-instruction call forms, and additive/subtractive data relocations including ULEB128 forms; builders rewrite request edges into concrete ones and synthesize GOT/stub sections. Risks and study notes: semantics depend on `LinkGraph::getPointerSize()`, relaxation uses explicit `AlignRelaxable` markers, and several relocation comments describe paired-instruction behavior that callers must preserve.

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/ppc64.h`
- Purpose: shared PPC64 relocation, TOC, and PLT/stub support with endian-aware inline fixups. Important symbols are `EdgeKind_ppc64`, `PLTCallStubKind`, stub-content tables, `TOCTableManager`, `PLTTableManager`, endian helpers for prefixed instructions, `relocateHalf16`, and templated `applyFixup`.
- Dependencies / integration: combines generic graph APIs with PPC64-specific TOC-relative addressing, branch/call stub synthesis, and big/little-endian instruction encoding; request edges are rewritten into concrete TOC/GOT/call edges. Risks and study notes: TOC semantics are central, external-call rewriting is stateful (`StubKind`), prefixed-instruction handling is subtle, and many relocations assume specific instruction adjacency / padding (e.g. restore-TOC path expects a `nop`).
