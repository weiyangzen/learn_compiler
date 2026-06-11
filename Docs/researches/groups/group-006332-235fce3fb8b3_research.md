## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/ELFLinkGraphBuilder.h`
- Purpose: shared ELF-to-`LinkGraph` construction layer. `ELFLinkGraphBuilderBase` manages common/debug sections; templated `ELFLinkGraphBuilder<ELFT>` does generic ELF section/symbol graphification and delegates relocation decoding to target subclasses.
- Important symbols/config: `buildGraph()` enforces `ET_REL` only, then runs `prepare()`, `graphifySections()`, `graphifySymbols()`, `addRelocations()`. `setProcessDebugSections` gates DWARF section inclusion. `excludeSection`, `makeTargetFlags`, and `getRawOffset` are target hooks.
- Dependencies: `llvm::object::ELFFile`, `LinkGraph`, `Section`, `Block`, `Symbol`, `orc::MemProt/MemLifetime`, `Expected/Error`, and target-specific edge-name callbacks passed into the constructor.
- Integration role: foundational builder reused by all ELF backends in this batch. It normalizes section permissions/lifetimes, creates content/zero-fill blocks, materializes common symbols, handles extended symbol tables (`SHT_SYMTAB_SHNDX`), and provides `forEachRel/forEachRelaRelocation` helpers for architecture code.
- Risks: multiple same-named sections with conflicting permissions hard-error; symbols extending past containing block hard-error; hidden/internal visibility handling is incomplete (`STV_DEFAULT` preemptibility FIXME); unnamed temporary symbols are handled specially but only when subclasses opt into flags/offset rewriting.
- Study notes: watch the distinction between ELF section index space and `GraphBlocks`; only `SHF_ALLOC` sections are guaranteed meaningful at runtime, while non-alloc sections get `NoAlloc` lifetime but still may exist in the graph.

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/ELF_aarch32.cpp`
- Purpose: ARM/Thumb ELF JITLink backend for 32-bit AArch32, covering graph creation, relocation decoding, fixup application, and default pass setup.
- Important symbols/config: `getJITLinkEdgeKind` / `getELFRelocationType` map ELF relocations to `aarch32::EdgeKind_aarch32`; `ELFLinkGraphBuilder_aarch32` overrides `makeTargetFlags` and `getRawOffset` to strip the Thumb bit from function symbol values while preserving callable-mode metadata via `aarch32::ThumbSymbol`.
- Dependencies: `aarch32::applyFixup`, `aarch32::readAddend`, `aarch32::ArmConfig`, `ARMTargetParser`, `ObjectFile::createELFObjectFile`, plus generic `JITLinkGeneric` and `ELFLinkGraphBuilder`.
- Integration role: `createLinkGraphFromELFObject_aarch32` derives target config from the ELF triple/ARM build attrs, chooses LE vs BE ELF type, and builds the graph; `link_ELF_aarch32` installs mark-live and arch-specific stub/GOT passes based on `ArmCfg.Stubs`.
- Risks: only `SHT_REL` relocations are supported; unsupported ARM relocations error immediately; `R_ARM_TARGET1` is mode-dependent via `ArmCfg.Target1Rel`; `StubsFlavor::Undefined` is assumed impossible after config resolution.
- Study notes: addends are implicit and read from instruction/data contents, unlike RELA-based backends. Thumb-function handling is the key ABI detail here.

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/ELF_aarch64.cpp`
- Purpose: AArch64 ELF backend with relocation validation, GOT/PLT/TLS descriptor synthesis, EH-frame support, and GOT symbol materialization.
- Important symbols/config: local enum `ELFAArch64RelocationKind` captures ELF relocation classes before mapping to `aarch64` edge kinds; `ELFJITLinker_aarch64::getOrCreateGOTSymbol` resolves or synthesizes `_GLOBAL_OFFSET_TABLE_`; `TLSInfoTableManager_ELF_aarch64` and `TLSDescTableManager_ELF_aarch64` build runtime TLS metadata sections.
- Dependencies: `aarch64` helpers (`applyFixup`, instruction classifiers like `isADR`, `isLoadStoreImm12`), `DWARFRecordSectionSplitter`, `EHFrameSupportImpl`, `DefineExternalSectionStartAndEndSymbols`.
- Integration role: builder converts RELA relocations into validated target edges, often checking the actual instruction encoding before accepting a relocation. `link_ELF_aarch64` adds `.eh_frame` splitting/fixing, live marking, external section symbol resolution, and post-prune GOT/TLS/stub construction.
- Risks: currently asserts only little-endian AArch64 object support; unsupported relocations hard-error; `R_AARCH64_TLSDESC_CALL` is silently ignored as a no-op edge-wise; GOT symbol fallback may bind to first block address if a GOT-relative reference exists but no GOT section is built.
- Study notes: this file uses a two-step relocation model: first classify ELF relocations, then validate opcode shape and convert into generic `aarch64` edge kinds. That validation is central to correctness.

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/ELF_hexagon.cpp`
- Purpose: Hexagon ELF backend with straightforward RELA relocation translation and minimal default pass pipeline.
- Important symbols/config: `ELFLinkGraphBuilder_hexagon::getRelocationKind` maps supported `R_HEX_*` relocations to `hexagon::EdgeKind_hexagon`; `ELFJITLinker_hexagon::applyFixup` delegates entirely to `hexagon::applyFixup`.
- Dependencies: `hexagon.h`, generic ELF graph builder, generic linker utilities, `ObjectFile::createELFObjectFile`.
- Integration role: `createLinkGraphFromELFObject_hexagon` accepts only `Triple::hexagon`/`ELF32LE`; `link_ELF_hexagon` currently just adds mark-live, then links.
- Risks: explicitly rejects `SHT_REL`; PLT/GD_PLT relocations are currently collapsed to plain branch edges with TODO comments noting that real GOT/PLT and TLS `__tls_get_addr` handling is absent; no EH-frame or external-call table building yet.
- Study notes: this is the leanest backend here. The important takeaway is which Hexagon relocations are already modeled and which linker-generated structures are deferred.

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/ELF_loongarch.cpp`
- Purpose: LoongArch ELF backend plus a substantial in-file relaxation engine for alignment and relocation shrinking/rewriting.
- Important symbols/config: `ELFJITLinker_loongarch::applyFixup` contains the architecture’s fixup semantics directly, including branches, page relocs, paired `PCAddHi20`/`PCAddLo12`, calls, arithmetic add/sub relocations, and ULEB128 patching. `relax()` runs iterative block/symbol/edge rewriting after allocation.
- Dependencies: `loongarch.h`, `DWARFRecordSectionSplitter`, `EHFrameSupportImpl`, generic GOT/PLT builders, generic ELF builder.
- Integration role: builder maps RELA relocations to `loongarch::EdgeKind_loongarch`, handles special `R_LARCH_MARK_LA` ignore and `R_LARCH_RELAX` modifier behavior, and the linker installs EH-frame passes, GOT/PLT build, and post-allocation relaxation.
- Risks: `getRelaxableRelocationKind` is mostly a stub (“ignore all relaxations now”), so only explicit `AlignRelaxable` flow is meaningfully handled; `R_LARCH_RELAX` assumes the immediately preceding edge is the relaxable one; paired `PCAddLo12` lookup depends on post-allocation `gatherLoongArchPCAddHi20`.
- Study notes: relaxation updates symbol offsets/sizes as bytes are removed, then rewrites block contents and edge offsets. This is one of the more stateful backends and worth reading alongside RISC-V for pattern comparison.

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/ELF_ppc64.cpp`
- Purpose: PPC64/PPC64LE ELF backend with TOC-centric GOT/PLT/TLS handling and endianness-parametric implementations.
- Important symbols/config: `.TOC.` / `__TOC__` constants and `ELFTOCBaseOffset` drive TOC base synthesis; `TLSInfoTableManager_ELF_ppc64` rewrites TLS-desc request edges into TOC-relative references; `buildTables_ELF_ppc64` constructs TOC header and merges `.got/.toc/.sdata/.sbss/.plt` into the synthesized TOC section.
- Dependencies: `ppc64.h`, `TableManager`, `DWARFRecordSectionSplitter`, `EHFrameSupportImpl`, generic ELF builder/generic linker.
- Integration role: builder maps RELA relocations to many PPC64 pointer/delta/TOC/call edge kinds, including local-entry offset adjustment for `R_PPC64_REL24`; linker adds EH-frame support, mark-live, post-prune TOC/GOT/PLT/TLS setup, and a post-allocation pass to define `.TOC.` as an absolute symbol.
- Risks: local-dynamic and local-exec TLS are rejected; `R_PPC64_PCREL_OPT` is ignored with TODO; several semantics depend on post-prune table building and post-allocation `.TOC.` definition, so pass order matters; assumes ELFv2 TOC layout with compatibility path for `.tocbss`.
- Study notes: this backend is dominated by TOC mechanics rather than simple GOT logic. Preexisting `.toc` blocks can already encode GOT entries and are registered before new ones are built.

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/ELF_riscv.cpp`
- Purpose: RISC-V ELF backend with GOT/PLT stub synthesis, fixup logic for many relocation forms, and an iterative relaxation pass for calls/alignment.
- Important symbols/config: `PerGraphGOTAndPLTStubsBuilder_ELF_riscv` synthesizes `$__GOT` and `$__STUBS`, rewrites `R_RISCV_GOT_HI20` and external-call edges, and emits fixed RV32/RV64 stub templates. `ELFJITLinker_riscv::applyFixup` implements opcode patching, HI20/LO12 pairing, ULEB128 pairing, and compressed-ISA relocations.
- Dependencies: `riscv.h`, `PerGraphGOTAndPLTStubsBuilder`, `DWARFRecordSectionSplitter`, `EHFrameSupportImpl`, generic ELF builder/linker utilities.
- Integration role: builder consumes RELA relocations, turning `R_RISCV_RELAX` into edge-kind mutation of the previous relocation. `link_ELF_riscv` adds EH-frame passes, mark-live, GOT/PLT stub building, and post-allocation relaxation.
- Risks: several fixups assume required relocation pairs exist (`R_RISCV_PCREL_HI20` for LO12, `R_RISCV_SET_ULEB128` for `SUB_ULEB128`); unsupported relaxations are silently ignored except calls; relaxation behavior depends on `+c`/`+zca` features in `SubtargetFeatures`.
- Study notes: the relaxation pipeline mirrors LoongArch structurally but is richer: it can shrink `auipc+jalr` calls to `jal` or compressed jumps and also rewrites alignment padding.

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/ELF_systemz.cpp`
- Purpose: SystemZ ELF backend with GOT/PLT/TLS-desc support, EH-frame handling, and GOT-base symbol synthesis.
- Important symbols/config: `TLSInfoTableManager_ELF_systemz` rewrites `RequestTLSDescInGOTAndTransformToDelta64FromGOT` into `Delta64FromGOT` against synthesized TLS info entries; `ELFJITLinker_systemz::getOrCreateGOTSymbol` resolves or creates `_GLOBAL_OFFSET_TABLE_`.
- Dependencies: `systemz.h`, `DWARFRecordSectionSplitter`, `DefineExternalSectionStartAndEndSymbols`, `EHFrameSupportImpl`, generic ELF builder/linker code.
- Integration role: builder accepts only `ELF64BE`/`Triple::systemz`, maps RELA relocations to SystemZ edge kinds including GOT-base, GOT-entry, PLT-relative, and TLS general-dynamic forms. Linker adds EH-frame passes, mark-live, GOT/PLT/TLS table build, external section symbol resolution, and a pre-fixup optimizer.
- Risks: `R_390_TLS_GDCALL` falls through with no kind assignment but still proceeds to edge creation, which looks suspicious from the visible code; unsupported relocations error immediately; only big-endian SystemZ is handled.
- Study notes: unlike x86/x86_64/AArch64, GOT-base-relative relocations are first-class edge kinds here, so the late-created GOT symbol is part of normal fixup semantics.

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/ELF_x86.cpp`
- Purpose: 32-bit x86 ELF backend with REL relocation parsing, GOT/PLT synthesis, and GOT symbol creation.
- Important symbols/config: `getRelocationKind` maps common `R_386_*` relocations to x86 edge kinds; addends are extracted from fixup bytes because ELF/x86 uses `SHT_REL`; `ELFJITLinker_x86::getOrCreateGOTSymbol` attaches `_GLOBAL_OFFSET_TABLE_` to the GOT section when present.
- Dependencies: `x86.h`, `DefineExternalSectionStartAndEndSymbols`, generic ELF builder, generic linker utilities.
- Integration role: `buildTables_ELF_x86` runs post-prune to create GOT/PLT entries; `link_ELF_x86` adds mark-live, table building, and `x86::optimizeGOTAndStubAccesses`.
- Risks: rejects `SHT_RELA`; `R_386_GOT32X` is temporarily treated like plain GOT32 with a TODO for relaxation support; no EH-frame passes are installed here.
- Study notes: compared with x86_64, this backend relies more on reading inline addends from existing instruction/data bytes, and its supported relocation set is relatively small.

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/ELF_x86_64.cpp`
- Purpose: x86-64 ELF backend with RELA relocation mapping, GOT/PLT/TLS-desc table construction, EH-frame handling, and GOT symbol synthesis.
- Important symbols/config: `TLSInfoTableManager_ELF_x86_64` rewrites TLS-desc GOT requests to `Delta32` against synthesized TLS info entries. Builder maps many `R_X86_64_*` forms, including relaxable GOT loads (`GOTPCRELX`, `REX_GOTPCRELX`) and adjusts `PLT32` addends by `+4`.
- Dependencies: `x86_64.h`, `TableManager`, `DWARFRecordSectionSplitter`, `DefineExternalSectionStartAndEndSymbols`, `EHFrameSupportImpl`, generic ELF builder/linker.
- Integration role: post-prune `buildTables_ELF_x86_64` creates GOT/PLT/TLS entries; post-allocation resolves section start/end symbols and GOT base; pre-fixup runs `x86_64::optimizeGOTAndStubAccesses`.
- Risks: rejects `SHT_REL`; some GOTPCRELX variants forcibly zero addends, so correctness depends on the corresponding optimizer/fixup contracts; unsupported relocations hard-error.
- Study notes: this file is the clearest example of JITLink’s “request edge” pattern: front-end relocations become semantic request edges, later passes materialize tables, then optimizers/fixups lower them.

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/JITLink.cpp`
- Purpose: core JITLink runtime utilities and top-level object-format dispatch.
- Important symbols/config: `JITLinkError` and its temporary `std::error_category`; formatting helpers (`getGenericEdgeKindName`, `getLinkageName`, `getScopeName`, `printEdge`); graph dump/splitting helpers; top-level `createLinkGraphFromObject` and `link`.
- Dependencies: format-specific front doors (`COFF.h`, `ELF.h`, `MachO.h`, `XCOFF.h`) and several target headers only for helper creators like `getAnonymousPointerCreator`.
- Integration role: central glue layer. It picks object readers by magic/object format, creates absolute-symbol graphs, provides block/symbol pretty-printing for debug output, and exposes architecture-sensitive anonymous pointer / jump-stub creators.
- Risks: `makeTargetOutOfRangeError` prints the fixup address using `E.getTarget().getAddress()` in the final line, which reads odd from the visible code; `splitBlockImpl` mutates symbol sizes/offsets and edge placement directly, so downstream invariants depend on correct ordering and caching.
- Study notes: `LinkGraph::dump` is very useful for understanding backend output. Also note that `link` dispatches purely on `Triple::ObjectFormat`, not file magic.

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/JITLinkGeneric.cpp`
- Purpose: implementation of the generic four-phase linker pipeline and graph pruning.
- Important symbols/config: `JITLinkerBase::linkPhase1..4` define pass ordering: pre-prune, prune, post-prune, allocation, post-allocation, symbol resolution, pre-fixup, fixups, post-fixup, finalize. `prune` performs liveness propagation over defined-symbol roots and block edges.
- Dependencies: `JITLinkContext`, `JITLinkMemoryManager`, `LinkGraphPassList`, `AsyncLookupResult`, plus linker-impl-provided `fixUpBlocks`.
- Integration role: all target-specific linkers inherit this flow via `JITLinker<LinkerImpl>`. This file is where async memory allocation and async symbol lookup are sequenced.
- Risks: `abandonAllocAndBailOut` asserts allocation already exists, so failures before allocation must take different paths; unresolved weak externals are tolerated, non-weak are asserted to have resolved; empty/no-alloc graphs bypass allocation entirely.
- Study notes: this is the best file for understanding pass timing. Many target files rely on very specific slots (`PostPrunePasses`, `PostAllocationPasses`, `PreFixupPasses`) defined here.

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/JITLinkGeneric.h`
- Purpose: declarations for the generic linker base/template and pruning API.
- Important symbols/config: `JITLinkerBase` owns `Ctx`, `G`, `Passes`, and in-flight allocation; `JITLinker<LinkerImpl>` provides the CRTP wrapper that calls target `applyFixup` through `fixUpBlocks`.
- Dependencies: only `JITLink.h`, but semantically this header is the contract between generic pipeline code and target-specific linker implementations.
- Integration role: every target linker class in this subset inherits `JITLinker<...>`. `fixUpBlocks` enforces that allocated sections cannot point at `NoAlloc` sections and ensures `NoAlloc` blocks get mutable graph-owned storage before fixups.
- Risks: `fixUpBlocks` asserts zero-fill blocks have only `KeepAlive` non-relocation edges; target implementations must obey pass ordering and provide `applyFixup` compatible with already-mutated graph state.
- Study notes: this file is small but establishes the runtime model: target backends do not own the pipeline, only the architecture-specific fixup semantics.

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/JITLinkMemoryManager.cpp`
- Purpose: memory layout/allocation implementation for JITLink, including graph-to-segment packing, in-process mapped-memory allocation, and a helper allocator for synthetic segment sets.
- Important symbols/config: `BasicLayout` groups blocks by `(MemProt, MemLifetime)`, computes content/zero-fill sizes and alignments, and assigns addresses/working memory in `apply()`. `InProcessMemoryManager` allocates two slabs (standard/finalize), applies page protections on finalize, and tracks deallocation actions.
- Dependencies: `JITLinkMemoryManager.h`, `JITLink.h`, `llvm::sys::Memory`, `orc::AllocActions`, `orc::shared::WrapperFunctionCall`.
- Integration role: used by `JITLinkerBase::linkPhase1/3/4` through the context’s memory manager. It is the bridge from logical `LinkGraph` layout to actual executable memory plus finalization/deallocation callbacks.
- Risks: layout fails if any segment alignment exceeds page size; total requested size must fit `size_t`; standard and finalize segments are allocated as one slab, which the FIXME notes can fragment memory; executable mappings rely on explicit instruction cache invalidation.
- Study notes: `NoAlloc` sections never enter this allocator path. `SimpleSegmentAlloc` is a utility for creating isolated segment layouts by building a temporary `LinkGraph`.

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/MachO.cpp`
- Purpose: top-level Mach-O object parsing/dispatch plus utility for synthesizing a local Mach-O header block inside a `LinkGraph`.
- Important symbols/config: `createLinkGraphFromMachOObject` switches on Mach-O magic and CPU type, only accepting 64-bit arm64/x86_64; `link_MachO` dispatches by target arch; `getOrCreateLocalMachOHeader` creates a `__TEXT,__lcl_macho_hdr` section containing a synthetic `mach_header_64`.
- Dependencies: Mach-O format constants/helpers, `MachO_arm64.h`, `MachO_x86_64.h`, generic `LinkGraph`.
- Integration role: peer to the ELF top-level dispatch in `JITLink.cpp`, but also provides a reusable helper for Mach-O backends that need a local header symbol in the graph.
- Risks: 32-bit Mach-O is outright unsupported; unsupported CPU types return generic errors; header synthesis currently only handles `aarch64` and `x86_64`.
- Study notes: unlike the ELF files above, this file is mostly dispatch/glue. The local-header creation path is the one implementation detail worth remembering because it mutates section ordinals to force the header first in layout.
