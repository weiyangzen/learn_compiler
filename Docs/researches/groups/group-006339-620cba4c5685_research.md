## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RuntimeDyldELF.h`
- Purpose: ELF-specific `RuntimeDyldImpl` subclass for MC-JIT runtime linking. It declares the ELF relocation pipeline, GOT/stub management, TLS handling, EH-frame registration, and architecture dispatch.
- Important symbols/configuration: `resolveRelocation(...)` overloads per target (`x86`, `x86_64`, `AArch64`, `ARM`, `LoongArch64`, `PPC32/64`, `SystemZ`, `BPF`, `RISCV`); `getMaxStubSize()` and `getStubAlignment()` encode ABI-specific stub requirements; MIPS ABI state is controlled via `setMipsABI`.
- Dependencies: built on `RuntimeDyldImpl`, LLVM object abstractions, `DenseMap`, `StringMap`, `SmallVector`, and `Triple::ArchType`. GOT-related helpers depend on `RelocationValueRef`, `RelocationEntry`, section IDs, and target-specific relocation kinds.
- Integration role: this is the central ELF loader contract used by concrete target logic, including GOT slot allocation, delayed relocations (`PendingRelocs`), IFUNC stub generation, and EH-frame bookkeeping (`UnregisteredEHFrameSections`).
- Risks: many behaviors are arch-conditional and stateful (`GOTSectionID`, `CurrentGOTIndex`, `SectionToGOTMap`, `IFuncStubSectionID`), so correctness depends on matching relocation semantics, stub sizing, and symbol-offset tracking exactly. MIPS and TLS paths are especially easy to break because they use deferred or synthetic relocations.
- Study notes: follow the data flow from `processRelocationRef` -> relocation classification -> GOT/stub allocation -> final `resolveRelocation`; pay attention to `RelocationValueRef` as the deduplication key for GOT/stub entries.

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RuntimeDyldImpl.h`
- Purpose: base implementation for runtime dynamic linkers across object formats. It owns section allocation state, symbol/relocation tables, error handling, and generic object-loading logic.
- Important symbols/configuration: `SectionEntry` models emitted sections with host address, target load address, stub space, allocation size, and original object address; `RelocationEntry` is the internal relocation record; `RelocationValueRef` represents a symbol/section target; `SymbolTableEntry` stores section/offset/flags.
- Dependencies: `RTDyldMemoryManager`, `RuntimeDyld`, `ObjectFile`, `JITSymbolResolver`, `JITSymbolFlags`, endianness utilities, `Triple`, `Mutex`, and LLVM ADTs.
- Integration role: subclasses override `resolveRelocation`, `processRelocationRef`, `isCompatibleFile`, and optionally symbol/GOT/stub hooks. Generic loading, section emission, external symbol resolution, address remapping, and relocation-list replay are centralized here.
- Risks: the class relies on stable section references (`std::deque<SectionEntry>`), deferred relocation lists, and coarse locking. Small mistakes in `SectionID` usage, addend interpretation, or endianness helpers can corrupt emitted code globally.
- Study notes: this header is the main abstraction boundary. Understand `Sections`, `Relocations`, `ExternalSymbolRelocations`, and `StubMap` first, then read format-specific subclasses as thin specializations over this framework.

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RuntimeDyldMachO.cpp`
- Purpose: shared Mach-O runtime-dyld implementation pieces, including object-info plumbing, common relocation helpers, EH-frame rewriting, pointer-table population, and architecture factory selection.
- Important symbols/configuration: `LoadedMachOObjectInfo`; `memcpyAddend`; `processScatteredVANILLA`; `getRelocationValueRef`; `makeValueAddendPCRel`; `populateIndirectSymbolPointersSection`; `RuntimeDyldMachO::create`.
- Dependencies: Mach-O object APIs (`MachOObjectFile`, `MachO::any_relocation_info`, dysymtab/section access), `LoadedObjectInfoHelper`, and target subclasses in `Targets/`.
- Integration role: provides reusable logic used by all Mach-O targets, especially scattered relocation handling and post-load EH-frame fixups via `RuntimeDyldMachOCRTPBase`.
- Risks: Mach-O addend extraction and scattered relocation processing depend on object-image addresses, not just load addresses. EH-frame registration mutates emitted FDE data in-place, so delta calculations must stay consistent with section mapping.
- Study notes: the CRTP base is important: `finalizeLoad` forces `__text`, `__eh_frame`, and `__gcc_except_tab` emission before target-specific finalization, then `registerEHFrames` patches FDE references using object-vs-memory deltas.

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RuntimeDyldMachO.h`
- Purpose: Mach-O-specific `RuntimeDyldImpl` layer plus a CRTP base for target implementations.
- Important symbols/configuration: `EHFrameRelatedSections`, `UnregisteredEHFrameSections`, `getRelocationEntry`, `processScatteredVANILLA`, `getRelocationValueRef`, `makeValueAddendPCRel`, `populateIndirectSymbolPointersSection`, and `RuntimeDyldMachOCRTPBase`.
- Dependencies: `RuntimeDyldImpl`, `llvm/Object/MachO.h`, Mach-O relocation enums, and LLVM formatting/debug infrastructure.
- Integration role: defines the common contract concrete Mach-O targets implement through `finalizeSection`, relocation parsing, and relocation resolution, while CRTP centralizes EH-frame handling.
- Risks: `getRelocationEntry` intentionally leaves addend decoding target-specific; callers must fill it correctly. The split between symbol-relative and section-relative `RelocationValueRef` handling is easy to misuse.
- Study notes: read this before the target headers; it explains the common “parse relocation -> compute `RelocationValueRef` -> maybe make PC-relative -> queue relocation” pattern reused across Mach-O backends.

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/Targets/RuntimeDyldCOFFAArch64.h`
- Purpose: COFF/AArch64 relocation parser and resolver, including synthetic long-branch stubs and COFF-specific unwind-section bookkeeping.
- Important symbols/configuration: helper encoders `add16`, `or32le`, `write32AArch64Imm`, `write32AArch64Ldr`, `write32AArch64Addr`; `INTERNAL_REL_ARM64_LONG_BRANCH26`; `generateRelocationStub`; `getImageBase`.
- Dependencies: `RuntimeDyldCOFF`, COFF relocation constants, COFF object/symbol APIs, endian helpers.
- Integration role: converts COFF relocations into `RelocationEntry` records, synthesizes stubs for out-of-range/external `BRANCH26`, and resolves instruction encodings during final relocation application.
- Risks: instruction-bitfield encoding is hand-written and range-sensitive. `ADDR32NB` and image-base computations assume a coherent section layout; branch/stub logic is easy to break if addend decoding changes.
- Study notes: the flow is parse raw encoded immediate from object bytes, optionally redirect through `generateRelocationStub`, then resolve with arch-specific encoders. The internal relocation type exists only to patch the generated stub body.

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/Targets/RuntimeDyldCOFFI386.h`
- Purpose: COFF/i386 relocation support for 32-bit x86.
- Important symbols/configuration: `getMaxStubSize()` returns 8-byte jump stub budget; `processRelocationRef` handles `DIR32`, `DIR32NB`, `REL32`, `SECTION`, `SECREL`; `resolveRelocation` writes 16/32-bit fixups.
- Dependencies: `RuntimeDyldCOFF`, COFF object APIs, relocation constants.
- Integration role: maps COFF relocations into section-based or external-symbol relocation lists, including DLL import indirection via `getDLLImportOffset`.
- Risks: `DIR32NB` approximates image base with `Sections[0].getLoadAddress()`, which is noted implicitly in the implementation and can be fragile. The external-symbol path uses a synthetic `SectionA == -1` convention that consumers must honor consistently.
- Study notes: compared with x86_64/AArch64 this backend is simpler: no EH-frame work and no branch-stub synthesis except inherited DLL import support.

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/Targets/RuntimeDyldCOFFThumb.h`
- Purpose: COFF/Thumb relocation support for ARM Thumb code, including Thumb symbol flag propagation and relocation resolution that preserves ISA-selection semantics.
- Important symbols/configuration: `isThumbFunc(...)`; `getJITSymbolFlags` stores Thumb state in `JITSymbolFlags::TargetFlags`; relocation support for `ADDR32`, `ADDR32NB`, `SECTION`, `SECREL`, `MOV32T`, and several branch forms.
- Dependencies: `RuntimeDyldCOFF`, COFF object/section APIs, COFF ARM relocation enums.
- Integration role: ensures relocations targeting Thumb functions set the low ISA-selection bit and that MOVW/MOVT pairs are rewritten correctly for absolute addresses.
- Risks: branch relocations `BRANCH20T`, `BRANCH24T`, and `BLX23T` are parsed but explicitly unresolved (`llvm_unreachable("unimplemented relocation")`), so supported input is narrower than the parser suggests. There is also an apparent 2-byte write for `IMAGE_REL_ARM_SECREL` in the resolver despite comments saying 32-bit.
- Study notes: this file is a good example of how LLVM threads target-specific symbol metadata through `JITSymbolFlags` to influence relocation encoding later.

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/Targets/RuntimeDyldCOFFX86_64.h`
- Purpose: COFF/x86_64 relocation engine with support for RIP-relative relocations, image-base-relative fixups, EH-frame registration for `.pdata`, and stub generation for external references.
- Important symbols/configuration: `getImageBase`, `write32BitOffset`, `generateRelocationStub`, `processRelocationRef`, `resolveRelocation`, `finalizeLoad`, `registerEHFrames`.
- Dependencies: `RuntimeDyldCOFF`, COFF AMD64 relocation enums, COFF object APIs.
- Integration role: handles common x86_64 COFF fixups and converts external `REL32*` / `ADDR32NB` references into local stubs when needed, then registers Windows unwind metadata through the memory manager.
- Risks: `ADDR32NB` depends on sections being ordered within 2GB of synthetic `ImageBase`; the code explicitly fatal-errors if layout constraints are violated. Stub rewriting mutates the original relocation first, then repoints later fixups into the stub.
- Study notes: the 14-byte stub budget matches a short jump plus embedded 64-bit absolute target; follow `generateRelocationStub` to see how original relocations are “consumed” and replaced by stub-local `ADDR64`.

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/Targets/RuntimeDyldELFMips.cpp`
- Purpose: ELF/MIPS relocation evaluation and application for O32, N32, and N64 ABIs.
- Important symbols/configuration: top-level `resolveRelocation`; `evaluateRelocation` / `applyRelocation` split for N32; `evaluateMIPS32Relocation`; `evaluateMIPS64Relocation`; `applyMIPSRelocation`; ABI-specific resolvers `resolveMIPSO32Relocation`, `resolveMIPSN32Relocation`, `resolveMIPSN64Relocation`.
- Dependencies: `RuntimeDyldELFMips.h`, ELF relocation constants, base-class GOT helpers (`SectionToGOTMap`, `getSectionLoadAddress`, `getGOTEntrySize`, `readBytesUnaligned`, `writeBytesUnaligned`).
- Integration role: implements the hardest ELF special case in this subset: multi-stage MIPS relocation semantics, including GOT-page calculations, GP-relative relocations, and multi-reloc N64 sequences (`r_type`, `r_type2`, `r_type3`).
- Risks: correctness depends on ABI mode flags set elsewhere, deferred multi-part relocations, and exact bit masking/sign handling. GOT initialization is side-effectful during evaluation for `CALL16`, `GOT_DISP`, and `GOT_PAGE`.
- Study notes: this file separates “compute relocated value” from “patch instruction bits,” which is useful for studying MIPS’s compositional relocation model. Watch how N64 chains multiple relocation subtypes through a single final write.

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/Targets/RuntimeDyldELFMips.h`
- Purpose: declaration layer for the ELF/MIPS specialization of `RuntimeDyldELF`.
- Important symbols/configuration: `RuntimeDyldELFMips`, `TargetPtrT`, override of `resolveRelocation`, protected ABI-specific resolvers, and private helpers for evaluation/application.
- Dependencies: inherits from `RuntimeDyldELF`, so it relies on ELF-wide GOT/stub infrastructure plus MIPS ABI flags set in the base.
- Integration role: isolates MIPS-specific relocation semantics from the general ELF backend while still reusing ELF section/symbol/GOT machinery.
- Risks: the public surface is small, but the private API shows N32’s two-phase evaluate/apply model versus O32/N64 direct resolution, which implies subtle ABI branching in callers.
- Study notes: use this as the map for reading the `.cpp`: O32 is 32-bit direct, N32 uses `evaluateRelocation`/`applyRelocation`, N64 handles packed relocation triplets.

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/Targets/RuntimeDyldMachOAArch64.h`
- Purpose: Mach-O/AArch64 target implementation with explicit addend decoding/encoding, GOT-entry synthesis, subtractor handling, and instruction-level relocation patching.
- Important symbols/configuration: `decodeAddend`, `encodeAddend`, `processRelocationRef`, `processGOTRelocation`, `processSubtractRelocation`, `resolveRelocation`, `getRelocName`.
- Dependencies: `RuntimeDyldMachO`, Mach-O ARM64 relocation enums, endian/aligned integer helpers, `SignExtend64`, and `StubMap` reused here as a GOT-entry cache.
- Integration role: converts Mach-O ARM64 relocations into either direct section/symbol relocations or synthetic GOT entries placed in stub space, then rewrites `adrp/add/ldr/branch` instruction encodings during resolution.
- Risks: instruction validation is assert-heavy and assumes encodings match expected opcodes. `ARM64_RELOC_ADDEND` is consumed as a prefix relocation, so iterator handling must remain exact. GOT relocation handling reuses per-section stub space, which couples alignment and section sizing.
- Study notes: this is one of the most self-contained target implementations here. The paired `decodeAddend`/`encodeAddend` functions are the key to understanding how LLVM treats Mach-O’s implicit and explicit addends.

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/Targets/RuntimeDyldMachOARM.h`
- Purpose: Mach-O/ARM target implementation supporting ARM and Thumb symbol flags, branch stubs, thumb/arm sectdiff forms, and indirect symbol pointer section finalization.
- Important symbols/configuration: `getJITSymbolFlags`, `modifyAddressBasedOnFlags`, `isAddrTargetThumb`, `decodeAddend`, `processBranchRelocation`, `processHALFSECTDIFFRelocation`, `finalizeSection`.
- Dependencies: `RuntimeDyldMachO`, Mach-O ARM relocation enums, `ARMJITSymbolFlags`, global symbol table state, section/object helpers.
- Integration role: handles ARM-specific relocation parsing, creates literal-load stubs for `BR24` / `THUMB_RELOC_BR22`, and fills Mach-O special sections like `__nl_symbol_ptr`.
- Risks: several relocation kinds are explicitly unimplemented. Thumb-vs-ARM correctness depends on flags being preserved through symbol ingestion and relocation target discovery. Branch handling mixes direct resolution with stub synthesis, which is sensitive to PC-bias rules.
- Study notes: this file shows how LLVM models ISA mode as symbol metadata rather than separate symbol classes. `processHALFSECTDIFFRelocation` is a dense but useful example of reconstructing split immediates from paired relocations.

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/Targets/RuntimeDyldMachOI386.h`
- Purpose: Mach-O/i386 target implementation with vanilla, `SECTDIFF`, jump-table, and indirect-symbol-pointer support.
- Important symbols/configuration: `processRelocationRef`, `processSECTDIFFRelocation`, `populateJumpTable`, `finalizeSection`, `resolveRelocation`.
- Dependencies: `RuntimeDyldMachO`, Mach-O generic relocation enums, dysymtab/indirect symbol table support.
- Integration role: parses both normal and scattered i386 relocations, reconstructs `A - B + C` forms for sectdiff relocations, and populates synthetic jump-table stubs in `__jump_table`.
- Risks: no stub budget beyond section-specific synthetic jump entries (`getMaxStubSize() == 0`), so special sections do the heavy lifting. PC-relative adjustment comments indicate historical subtlety around external addends.
- Study notes: `populateJumpTable` demonstrates how Mach-O’s indirect symbol machinery feeds runtime relocation generation rather than direct relocation resolution.

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/Targets/RuntimeDyldMachOX86_64.h`
- Purpose: Mach-O/x86_64 target implementation with GOT-entry synthesis and subtractor relocation handling.
- Important symbols/configuration: `processRelocationRef`, `resolveRelocation`, `processGOTRelocation`, `processSubtractRelocation`; `getMaxStubSize()` is 8, used as GOT-entry storage in section stub space.
- Dependencies: `RuntimeDyldMachO`, Mach-O x86_64 relocation enums, section/object helpers.
- Integration role: rewrites signed/unsigned/branch relocations, turns `X86_64_RELOC_GOT` and `GOT_LOAD` into local synthetic GOT entries, and reconstructs paired subtractor relocations into `RelocationEntry::SectionPair`.
- Risks: PC-relative handling subtracts `FinalAddress + 4` for all PC-rel forms, so callers must have normalized addends correctly. GOT processing mutates `Value.Offset` and stores 8-byte entries in stub space, which is compact but easy to misread.
- Study notes: compared with ARM64 Mach-O, this backend is smaller because instruction encoding is mostly direct-width writes; the interesting part is GOT lowering rather than opcode patching.

## `sources/llvm-project/llvm/lib/ExecutionEngine/SectionMemoryManager.cpp`
- Purpose: concrete section-based memory manager for MCJIT/RuntimeDyld. It allocates code/RO/RW blocks, tracks pending/free memory, applies final permissions, and manages instruction-cache invalidation.
- Important symbols/configuration: `reserveAllocationSpace`, `allocateSection`, `finalizeMemory`, `applyMemoryGroupPermissions`, `trimBlockToPageSize`, `invalidateInstructionCache`, `DefaultMMapper`.
- Dependencies: `SectionMemoryManager` API, `sys::Memory`, `sys::Process`, LLVM alignment utilities, platform page size.
- Integration role: this is the execution-side allocator that `RuntimeDyldImpl` and subclasses depend on for contiguous, aligned section placement and later permission transitions to RX/R.
- Risks: the allocator uses free-block reuse and pending-prefix coalescing, which is subtle. `reserveAllocationSpace` deliberately clears free lists to avoid ABI-breaking fragmented layouts. Failure paths mostly return null / silent early returns rather than rich errors.
- Study notes: the main design constraint is keeping code, rodata, and rwdata suitably aligned and near each other while allowing later permission flips. The comment about ARM ABI and ordered layout connects directly to COFF `ADDR32NB` / long-branch behavior.

## `sources/llvm-project/llvm/lib/ExecutionEngine/TargetSelect.cpp`
- Purpose: target-selection logic used by `EngineBuilder` to choose a `TargetMachine` for the execution engine.
- Important symbols/configuration: `EngineBuilder::selectTarget()` overloads; uses module triple when not interpreting; accepts `-march`, `-mcpu`, and `-mattr` style parameters; propagates `EmulatedTLS`.
- Dependencies: `ExecutionEngine`, `Module`, `TargetRegistry`, `TargetMachine`, host triple utilities, `SubtargetFeatures`.
- Integration role: bridges high-level execution-engine configuration to backend target creation before JIT compilation or object emission.
- Risks: triple rewriting is partial: if `-march` names a backend but does not map to a known `Triple::ArchType`, the original/host triple survives. Error reporting is string-based and only active when `ErrorStr` is set.
- Study notes: this file is small but important context for why `RuntimeDyld` sees a particular `Triple::ArchType`; it packages user feature selections into the backend-facing `FeaturesStr`.

## `sources/llvm-project/llvm/lib/Extensions/CMakeLists.txt`
- Purpose: declares the `LLVMExtensions` component library build rule.
- Important symbols/configuration: `add_llvm_component_library(LLVMExtensions Extensions.cpp LINK_COMPONENTS Support)`.
- Dependencies: build-time dependency on LLVM’s `Support` component only.
- Integration role: produces the library that anchors pass-plugin extension references gathered in `Extensions.cpp`.
- Risks: minimal, but the library’s usefulness depends entirely on generated/declared extension hooks in included headers.
- Study notes: this is purely build wiring; there is no extra header install/config logic here.

## `sources/llvm-project/llvm/lib/Extensions/Extensions.cpp`
- Purpose: defines an anchor function that forces pass-plugin extension entry points to be referenced.
- Important symbols/configuration: macro expansion over `llvm/Support/Extension.def`; declares `get${Ext}PluginInfo()` and calls each from `llvm::details::extensions_anchor()`.
- Dependencies: `llvm/Plugins/PassPlugin.h` and the generated extension list in `Extension.def`.
- Integration role: ensures extension plugin info symbols are kept reachable/linked, acting as a centralized registration anchor.
- Risks: correctness depends on `Extension.def` contents matching available plugin info functions. Since the file is macro-driven, missing declarations show up as link/compile errors rather than local logic errors.
- Study notes: this is a classic LLVM pattern: use `.def` indirection to keep plugin extension lists declarative.

## `sources/llvm-project/llvm/lib/FileCheck/CMakeLists.txt`
- Purpose: declares the `LLVMFileCheck` component library build rule.
- Important symbols/configuration: builds from `FileCheck.cpp`; exposes additional header dir `${LLVM_MAIN_INCLUDE_DIR}/llvm/FileCheck`; links explicitly against `LLVMSupport`.
- Dependencies: build-time dependency is `LLVMSupport`.
- Integration role: packages the FileCheck implementation as an LLVM component library with the expected public include path.
- Risks: minimal; this is straightforward CMake wiring.
- Study notes: unlike the `LLVMExtensions` CMake file, this one uses `target_link_libraries` directly rather than `LINK_COMPONENTS`, which is worth noting when tracing component dependency style.
