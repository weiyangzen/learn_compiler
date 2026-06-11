## `sources/llvm-project/llvm/include/llvm/MC/MCSection.h`
Core MC layout model: `MCFragment` represents contiguous section pieces with typed variants (`FT_Data`, `FT_Relaxable`, alignment, DWARF, CodeView, etc.), parent-owned content/fixup/operand storage, and a tail union for per-kind metadata; `MCSection` owns subsection fragment lists, section begin/end symbols, alignment, linker-relaxable tracking, and storage arenas. Integration is central to `MCAssembler`/`MCStreamer`/`MCObjectStreamer`; risks are heavy kind-sensitive access via `assert`, tight parent-storage coupling, trivial-destructor/lifetime assumptions, and subtle fixed-vs-variable content/fixup offset rules during relaxation.

## `sources/llvm-project/llvm/include/llvm/MC/MCSectionCOFF.h`
COFF-specific `MCSection` adds `Characteristics`, COMDAT symbol/selection, unique IDs, and lazily assigned WinCFI section IDs used to keep `.text` to `.pdata`/`.xdata` one-to-one for the incremental linker. Important visible policy: constructor derives `IsText`/`IsBss` from COFF flags, rejects pre-set alignment bits, and `isImplicitlyDiscardable()` treats `.debug*` as discardable; risk is mutable section metadata kept specifically to honor parser directives like `.linkonce`.

## `sources/llvm-project/llvm/include/llvm/MC/MCSectionDXContainer.h`
Minimal DXContainer section wrapper: constructor only maps `SectionKind` to base `MCSection` text/non-virtual properties. This file’s role is format tagging rather than behavior; there is effectively no extra state, so behavior must live elsewhere.

## `sources/llvm-project/llvm/include/llvm/MC/MCSectionELF.h`
ELF section specialization stores `sh_type`, `sh_flags`, `EntrySize`, optional group signature plus COMDAT bit (`PointerIntPair`), optional `SHF_LINK_ORDER` target symbol, and writer offsets. Constructor side effects matter: grouped sections require a signature symbol and mark it as a signature; study the invariants around group membership, uniqueness, and `LinkedToSym` because accessors assume those relationships are already valid.

## `sources/llvm-project/llvm/include/llvm/MC/MCSectionGOFF.h`
GOFF section model carries alternate external name, parent section ordering, a union of GOFF SD/ED/PR attributes, symbol type, BSS/length/emitted flags, and helpers for text style and external naming. Integration is GOFF-specific symbol emission order and section typing; risks are union access guarded only by `isSD()/isED()/isPR()` asserts and side effects like ADA/PR handling requiring non-zero length elsewhere.

## `sources/llvm-project/llvm/include/llvm/MC/MCSectionMachO.h`
Mach-O section specialization stores fixed 16-byte segment name, `TypeAndAttributes`, `Reserved2` stub size, Mach-O writer layout order, and per-fragment defining atoms. Important APIs are `ParseSectionSpecifier`, atom allocation/access, and section/type attribute queries; risks are non-null-terminated segment storage and atom bookkeeping that must stay aligned with fragment layout.

## `sources/llvm-project/llvm/include/llvm/MC/MCSectionSPIRV.h`
Extremely small SPIR-V section type: it currently constructs a base `MCSection` with empty name, text=true, virtual=false, and no begin symbol. The explicit TODO about adding `Name` signals this is a placeholder abstraction with limited format-specific metadata in this header.

## `sources/llvm-project/llvm/include/llvm/MC/MCSectionWasm.h`
Wasm section specialization tracks uniqueness, COMDAT/group symbol, object-section offset, data segment index, passive-segment state, metadata/data classification, and segment flags. It integrates Wasm data/code lowering and relocation addressing; risks are format-dependent interpretation of `SectionOffset`, plus `setPassive()`/`getPassive()` asserting data-section-only usage.

## `sources/llvm-project/llvm/include/llvm/MC/MCSectionXCOFF.h`
XCOFF `MCSection` represents csects and DWARF sections with optional `CsectProperties`, a required qualified-name symbol, symbol-table rename support, optional DWARF subtype flags, multi-symbol allowance, remembered `SectionKind`, and format-specific default alignments. Constructor logic is important: virtuality depends on XCOFF symbol/storage type, `QualName` is bound back to the section, and default alignment differs for program code vs others; risk is dual-mode behavior (`isCsect()` vs `isDwarfSect()`) with many accessors valid only for one mode.

## `sources/llvm-project/llvm/include/llvm/MC/MCStreamer.h`
This is the high-level emission interface for assembly/object generation: it owns section stack/current fragment state, DWARF and Windows EH frame stacks, target streamer hookup, padding policy, and an enormous virtual API for directives, data emission, section/symbol management, relocations, CFI, CodeView, platform-specific metadata, and instruction streaming. Integration role is central across MC, object writers, and target backends; study invariants around `CurFrag`, `switchSection`, frame lifetimes, and current-section consistency because much of the contract is stateful and ordering-sensitive rather than type-enforced.

## `sources/llvm-project/llvm/include/llvm/MC/MCSubtargetInfo.h`
Subtarget descriptor holds target triple, CPU/tune CPU strings, processor tables, feature bits/string, scheduling tables, itineraries, and hooks for feature toggling, schedule resolution, hw modes, and cache/prefetch properties. Its main integration role is target-specific capability/scheduling lookup for assembly, emission, and MCA; risks are that many behaviors depend on correct feature-string formatting and proper `InitMCProcessorInfo`/feature propagation, while default virtual hooks often return neutral values.

## `sources/llvm-project/llvm/include/llvm/MC/MCSymbol.h`
Base MC symbol stores name-table entry reuse, kind (`Regular`, `Equated`, `Common`), fragment/section/absolute association, external/private/weak/reloc flags, common alignment encoding, generic flags/index, and either offset/common size/value through a union. Important behavior includes lazy fragment discovery for non-weak aliases, redefinable symbols, common declaration checks, and absolute pseudo-fragment handling; risk comes from bit-packed state, many accessor preconditions, and the fact that symbol “definition” semantics depend on fragment state rather than a standalone enum.

## `sources/llvm-project/llvm/include/llvm/MC/MCSymbolCOFF.h`
COFF symbol subclass adds `Type` plus packed flags for storage class, SafeSEH, and weak-external characteristics. It is a thin format adapter over `MCSymbol`; study it mainly for how generic `Flags` bits are repurposed into COFF symbol-table fields.

## `sources/llvm-project/llvm/include/llvm/MC/MCSymbolELF.h`
ELF symbol subclass adds optional `SymbolSize` and format-specific setters/getters for visibility, `other`, type, binding, weakref/signature, and memtag state. The important point is that ELF-specific symbol table fields are exposed here rather than on `MCSymbol`; callers must treat unset size/binding as meaningful state.

## `sources/llvm-project/llvm/include/llvm/MC/MCSymbolGOFF.h`
GOFF symbol adds alternate external naming, associated data area (`ADA`), code/data/linkage attributes, and hidden/weak/indirect flags with helpers to derive binding scope/strength. Integration is tight with `MCSectionGOFF`: `setADA()` mutates the associated section’s `RequiresNonZeroLength`, so symbol configuration visibly feeds section-emission policy.

## `sources/llvm-project/llvm/include/llvm/MC/MCSymbolMachO.h`
Mach-O symbol repacks generic flags as `n_desc`-style state: reference type, Thumb/no-dead-strip/weak/symbol-resolver/alt-entry/cold, plus common-alignment encoding when serializing flags. Important study point is `isSymbolLinkerVisible()` for temp labels and `getEncodedFlags()` which can `report_fatal_error` on invalid common alignment, making serialization stricter than simple storage.

## `sources/llvm-project/llvm/include/llvm/MC/MCSymbolTableEntry.h`
Defines `MCSymbolTableValue`, the `StringMap` payload used by `MCContext`: optional `Symbol*`, next temporary-ID counter, and a `Used` bit even when no symbol object exists. Its role is memory/layout infrastructure for symbol uniquing and unnamed temp generation, not symbol semantics.

## `sources/llvm-project/llvm/include/llvm/MC/MCSymbolWasm.h`
Wasm symbol carries optional Wasm symbol type, visibility/weak/comdat/linking-section suppression flags, import/export naming, GOT/init-array usage, function signature, global/table typing, and optional symbol size. Visible defaults matter: absent type implies data, absent import module defaults to `"env"`, and absent import name defaults to the symbol name; these silent defaults are the main study risk.

## `sources/llvm-project/llvm/include/llvm/MC/MCSymbolXCOFF.h`
XCOFF symbol stores optional storage class, optional per-symbol code model, backpointer to represented csect, visibility, rename state, and an EH-info flag. Integration is with `MCSectionXCOFF` and XCOFF symbol-table naming rules; risk is that several getters assert that optional state was initialized first.

## `sources/llvm-project/llvm/include/llvm/MC/MCTargetOptions.h`
Configuration bag for MC emission: booleans for relaxation, warnings, temp labels, FDPIC, debug formats, encoding display, comments, SFrame/compact-unwind, PowerPC naming, plus enums for DWARF unwind and ELF section-symbol relocation strategy, and strings/vectors for ABI, assembler language, split DWARF, IAS paths, printer options, and CodeView build info. This header is pure configuration plumbing, but these defaults can materially change object semantics, debug output, and relocation policy.

## `sources/llvm-project/llvm/include/llvm/MC/MCTargetOptionsCommandFlags.h`
Command-line bridge for MC target options: exposes getters for each registered flag, a static registrar `RegisterMCTargetOptionsFlags`, and `InitMCTargetOptionsFromFlags()` to materialize an `MCTargetOptions`. Integration role is tool-facing flag wiring rather than emission logic.

## `sources/llvm-project/llvm/include/llvm/MC/MCValue.h`
Small POD for a relocatable expression in canonical form `specifier(SymA - SymB + Cst)`, with helpers for absolute and symbolic construction. It is intentionally simple for use in unions and relocation paths; the main study note is that `SymB` support is target-dependent, so consumers cannot assume full subtraction semantics.

## `sources/llvm-project/llvm/include/llvm/MC/MCWasmObjectWriter.h`
Defines the Wasm object-target writer interface: format tag, `is64Bit`/`isEmscripten` properties, and target hook `getRelocType(...)` based on `MCValue`, fixup, section, and locality. Factory functions build standard or DWO writers; integration is relocation typing for Wasm object emission.

## `sources/llvm-project/llvm/include/llvm/MC/MCWasmStreamer.h`
Wasm object streamer specialization overrides section changes, label placement, symbol attributes, common/local common handling, ELF-style size assignment, `.ident`, and finalization, with one explicit state bit `SeenIdent`. It is the Wasm-specific `MCObjectStreamer` front-end; reset semantics show that `.ident` handling is per-emission state, not global.

## `sources/llvm-project/llvm/include/llvm/MC/MCWin64EH.h`
Win64 EH helpers provide named constructors mapping high-level unwind actions to `WinEH::Instruction` opcodes and three unwind-emitter subclasses for x64/ARM/ARM64. The visible risk is encoded threshold logic in helpers like `Alloc` and `Save*`, where opcode choice depends on size/offset cutoffs.

## `sources/llvm-project/llvm/include/llvm/MC/MCWinCOFFObjectWriter.h`
COFF object-writer layer defines target hook `getRelocType(...)`, optional relocation suppression, and a concrete `WinCOFFObjectWriter` that owns target/object/DWO writers, incremental-linker mode, section-number lookup, relocation recording, and symbol-difference resolution. Integration role is final COFF emission policy; risk is that correctness depends on COFF-specific cross-section/PC-relative resolution choices not visible here.

## `sources/llvm-project/llvm/include/llvm/MC/MCWinCOFFStreamer.h`
COFF streamer specializes object emission with COFF symbol definitions, storage class/type directives, SafeSEH, section-relative/image-relative encodings, common symbols, weak refs, `.ident`, Windows EH handler data, CG profile entries, and finish-time work. The class also tracks a current symbol while emitting symbol definitions, so ordering/state bugs are a likely study focus.

## `sources/llvm-project/llvm/include/llvm/MC/MCWinEH.h`
Generic Windows EH model: `Instruction` records opcode/register/offset anchored at a label; `FrameInfo` stores function range, handlers, prolog/epilog instructions, packed metadata, unwind version, chained-parent linkage, and split-function segments; `UnwindEmitter` is the abstract backend. This is shared infrastructure under Win64/ARM unwind emission, and it is strongly order-dependent mutable state.

## `sources/llvm-project/llvm/include/llvm/MC/MCXCOFFObjectWriter.h`
XCOFF target writer exposes format tag, `is64Bit`, and target relocation classification as `(type, sign/size)` pairs; abstract `XCOFFObjectWriter` adds AIX CPU type and hooks for exception-table and embedded-metadata entries. Its role is final XCOFF-specific serialization, with relocation encoding split from higher-level streamer logic.

## `sources/llvm-project/llvm/include/llvm/MC/MCXCOFFStreamer.h`
XCOFF object streamer overrides section changes, symbol attributes, common/local common emission, linkage+visibility directives, `.ref`, `.rename`, exception directives, and embedded C_INFO metadata. It is the XCOFF-specific emission front-end that translates assembler directives into writer state.

## `sources/llvm-project/llvm/include/llvm/MC/MachineLocation.h`
Tiny value type for machine-frame locations: either a direct register or an indirect register-based location, plus `VirtualFP` sentinel for abstract frame pointer use. There is almost no policy here; the main note is that “indirect” is encoded only by a boolean on the same register number.

## `sources/llvm-project/llvm/include/llvm/MC/SectionKind.h`
`SectionKind` is the MC classification lattice for section properties, with predicates spanning metadata, exclusion, executable, mergeable string/const, TLS, BSS/common/data, and read-only-with-relocation classes. It is target-mapping input rather than a format itself; risk is that callers must choose the deepest correct kind up front because downstream mapping logic depends on those predicates.

## `sources/llvm-project/llvm/include/llvm/MC/StringTableBuilder.h`
Utility for building format-specific string tables with optional suffix deduplication/reordering, per-string priorities, alignment, finalization modes, and output writing. Important behavior: offsets returned by `add()` are unstable after `finalize()` but preserved by `finalizeInOrder()`, so users must pick the mode that matches their offset bookkeeping.

## `sources/llvm-project/llvm/include/llvm/MC/TargetRegistry.h`
This is LLVM’s MC target factory/registration hub: global `Target` records constructor pointers for asm info, object file info, register/subtarget/instruction info, backends, parsers, printers, streamers, relocation info, symbolizers, MCA helpers, and more, while `TargetRegistry` manages lookup and registration. Integration role is foundational for backend discovery; key risks are nullable constructor slots, feature-string format validation, and global-registration/thread-safety assumptions during initialization.

## `sources/llvm-project/llvm/include/llvm/MCA/CodeEmitter.h`
`llvm-mca` utility that computes and caches instruction encodings for an `MCInst` sequence, returning them as `StringRef` slices into an internal `SmallString` buffer. Study point: encoding cache is keyed by instruction index (`MCID`) and stores `(base,length)` pairs, so callers rely on sequence stability.

## `sources/llvm-project/llvm/include/llvm/MCA/Context.h`
MCA `Context` owns simulated hardware units plus references to `MCRegisterInfo` and `MCSubtargetInfo`, and can build default out-of-order or in-order pipelines from `PipelineOptions`, `SourceMgr`, and `CustomBehaviour`. It is orchestration glue for pipeline construction rather than scheduling logic itself.

## `sources/llvm-project/llvm/include/llvm/MCA/CustomBehaviour.h`
Defines MCA extension points: `InstrPostProcess` for per-instruction mutation after lowering, `CustomBehaviour` for target-specific hazards and extra views, `Instrument`/`LatencyInstrument` for encoded annotations, and `InstrumentManager` for turning instruments into scheduling-class or descriptor customizations. Integration role is target-side correction/augmentation of schedule-model limits; risks are silent fallback defaults (`supportsInstrumentType`, ignored instruments, no-op hazard checks) unless backends override them.
