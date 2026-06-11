## `sources/llvm-project/llvm/lib/DWARFLinker/Parallel/DIEGenerator.h`
- Purpose: thin helper for constructing output `DIE` trees and attribute payloads during cloning; wraps `BumpPtrAllocator`, the target `DwarfUnit`, and the current `OutputDIE`.
- Important symbols: `createDIE`, `addChild`, scalar/string/block/location attribute helpers, and `finalizeAbbreviations`, which generates a `DIEAbbrev`, interns it through `DwarfUnit::assignAbbrev`, sets the abbrev number, and optionally shifts tracked offsets by the ULEB size of that abbrev number.
- Dependencies: `llvm/CodeGen/DIE.h` for `DIE`, `DIELoc`, `DIEBlock`, `DIEValue`; `DWARFLinkerUnit.h`/`DWARFLinkerGlobalData.h`; `getULEB128Size` for abbrev-number sizing.
- Integration role: this is the low-level writer used by `CompileUnit` and `TypeUnit` when materializing cloned DIEs before section emission.
- Risks/study notes: heavy reliance on caller invariants (`OutputDIE` non-null, form/size assertions for `block1/2/4`, `DW_FORM_strx` only in `addIndexedStringAttribute`); placeholder APIs (`0xBADDEF`) signal later patching is mandatory.

## `sources/llvm-project/llvm/lib/DWARFLinker/Parallel/DWARFEmitterImpl.cpp`
- Purpose: target-aware emission bridge that uses LLVM MC/AsmPrinter infrastructure to serialize DWARF sections such as `.debug_info`, `.debug_abbrev`, `.debug_names`, and Apple accelerator tables.
- Important symbols: `init` builds `MCContext`, `MCObjectFileInfo`, `MCStreamer`, `TargetMachine`, and `AsmPrinter`; `emitCompileUnitHeader` encodes DWARF v4/v5 header differences and tracks `DebugInfoSectionSize`; `emitDebugNames` and `emitApple*` select the proper sections and delegate to LLVM table emitters.
- Dependencies: LLVM MC/target registry stack, `DWARFLinkerCompileUnit.h`, `DWARF5AccelTable`, `AccelTable`, and `DWARFLinker::OutputFileType`.
- Integration role: `DwarfUnit::emitDebugInfo` and linker-wide accelerator emission use this class instead of hand-serializing complex DWARF encodings.
- Risks/study notes: initialization failure paths are extensive and target-dependent; `.debug_names` currently documents lack of type-unit support; `emitCompileUnitHeader` writes abbrev offsets as placeholders, so later patching must stay aligned with header-size accounting.

## `sources/llvm-project/llvm/lib/DWARFLinker/Parallel/DWARFEmitterImpl.h`
- Purpose: declaration of the MC/AsmPrinter-backed DWARF emitter used after cloning is complete.
- Important symbols/configuration: `emitAbbrevs`, `emitCompileUnitHeader`, `emitDIE`, `emitDebugNames`, `emitAppleNames/Namespaces/Objc/Types`, `finish`, and `getDebugInfoSectionSize`; the private `emitStringsImpl` template is declared here but not shown in this subset.
- Dependencies: `DWARFLinkerCompileUnit.h`, LLVM CodeGen/MC headers, `TargetMachine`, `Swift.h`, and `DWARFLinker` public API enums.
- Integration role: concentrates all object/assembly-stream creation details so higher layers can treat section emission as a simple service.
- Risks/study notes: ownership is subtle (`MAB`, `MCE`, `MS`, `MIP` are transferred to other MC objects); consumers must initialize LLVM targets externally as noted in the file comment.

## `sources/llvm-project/llvm/lib/DWARFLinker/Parallel/DWARFLinker.cpp`
- Purpose: factory shim only; `DWARFLinker::createLinker` returns `std::make_unique<DWARFLinkerImpl>`.
- Dependencies: `DWARFLinkerImpl.h`, `DependencyTracker.h`.
- Integration role: public construction boundary between the exported `DWARFLinker` API and the parallel implementation class.
- Risks/study notes: no logic here; useful mainly as the API entrypoint location.

## `sources/llvm-project/llvm/lib/DWARFLinker/Parallel/DWARFLinkerCompileUnit.cpp`
- Purpose: core per-CU pipeline implementation: load source DIEs, analyze structure/liveness, resolve references, clone DIEs, rewrite ranges/locations/line tables/macros, and emit per-unit sections.
- Important symbols: stage-reset/load helpers, `analyzeDWARFStructureRec`, `resolveDIEReference`, `cloneAndEmit`, recursive `cloneDIE`, `createPlainDIEandCloneAttributes`, `createTypeDIEandCloneAttributes`, `allocateTypeDie`, line-table filtering/patching helpers, and emitters for locations, ranges, macros, aranges, and `.debug_addr`.
- Dependencies: many local helpers (`AcceleratorRecordsSaver`, `DIEAttributeCloner`, `DIEGenerator`, `DependencyTracker`, `SyntheticTypeNameBuilder`) plus DWARF parser types, filesystem/path utilities, and relocation/address services from `DWARFFile`.
- Integration role: this is the main transformation engine for a source compile unit, producing the section fragments later glued together by `DWARFLinkerImpl`.
- Risks/study notes: concurrency is explicit (`RangesMutex`, `LabelsMutex`, atomics, spinlock-like type allocation); many code paths depend on deferred patching and placeholder values; DWARF v5/v4 behaviors diverge throughout; several warnings show unsupported or lossy rewrites (`DW_MACRO_*_strx`, `DW_MACRO_import`, some `DW_OP_*` encodings, malformed references/ranges).
- Study focus: follow the stage machine from analysis through `cloneAndEmit`, then inspect how `StmtSeqListAttributes`, DIE-ref patches, and `DebugAddrIndexMap` tie cloning to later section fixups.

## `sources/llvm-project/llvm/lib/DWARFLinker/Parallel/DWARFLinkerCompileUnit.h`
- Purpose: declares `CompileUnit`, the main mutable state holder for one source CU during parallel linking, plus `UnitEntryPairTy` and reference-resolution helpers.
- Important symbols/configuration: `Stage` enum models the pipeline; `DIEInfo` packs placement/liveness/scope flags into an atomic bitfield; public APIs expose loading, liveness/dependency passes, cloning/emission, DIE offset/type-entry tables, line-table stmt-sequence tracking, and reference/range helpers.
- Dependencies: derives from `DwarfUnit`; depends on `DWARFFile`, `TypeUnit`, `DependencyTracker`, `SyntheticTypeNameBuilder`, `OutputSections`, and DWARF parser types.
- Integration role: defines the contract used by `DWARFLinkerImpl::LinkContext` to drive units through the pipeline and by other helper classes to record patches, offsets, and accelerator metadata.
- Risks/study notes: several arrays are read/written through `reinterpret_cast` to atomics, so correctness depends on storage/layout assumptions; state is intentionally mutable across stages and must be reset carefully; comments around `DW_AT_LLVM_stmt_sequence` are important for understanding non-address-based sequence matching.

## `sources/llvm-project/llvm/lib/DWARFLinker/Parallel/DWARFLinkerGlobalData.h`
- Purpose: shared process-wide services and options container for the parallel linker.
- Important symbols/configuration: `DWARFLinkerOptions` stores target DWARF version, threading, ODR/update modes, accelerator-table selections, Swift interface and object-prefix maps, and verification hooks; `LinkingGlobalData` exposes per-thread allocator, string pool, handlers, and optional target triple.
- Dependencies: `TypePool.h`, public `DWARFLinker` API types, `StringPool`, and `PerThreadBumpPtrAllocator`.
- Integration role: centralizes shared allocators, strings, options, and diagnostics used by all `DwarfUnit`/`LinkContext` instances.
- Risks/study notes: several options are documented as asynchronously accessed; callers must set configuration before link-time parallel work starts.

## `sources/llvm-project/llvm/lib/DWARFLinker/Parallel/DWARFLinkerImpl.cpp`
- Purpose: top-level orchestration for the full link: option validation, object/CU discovery, module loading, parallel stage execution, frame/CIE handling, string/section offset assignment, patching, common-section emission, and final output writing.
- Important symbols: `DWARFLinkerImpl::link`, `LinkContext::link`, `linkSingleCompileUnit`, module helpers (`registerModuleReference`, `loadClangModule`), `.debug_frame` scan/registry/emission (`scanFrameData`, `registerCIEs`, `emitDebugFrame`), and post-processing (`assignOffsets*`, `patchOffsetsAndSizes`, `emitStringSections`, accelerator emission).
- Dependencies: `DependencyTracker`, DWARF utilities, LLVM parallel/thread-pool utilities, MC-backed `DwarfEmitterImpl`, and many section/string abstractions from the local DWARFLinker implementation.
- Integration role: owns all object contexts and the optional artificial type unit, schedules per-CU work, then glues independently produced fragments into the final DWARF output stream.
- Risks/study notes: heavy parallelism plus captured references in lambdas make ordering important; `Verbose` forces single-thread mode; `.debug_frame` code only supports DWARF32 input and notes a missing post-glue >4GB overflow check; module loading suppresses some errors on the second pass and treats skeleton/module CUs specially.

## `sources/llvm-project/llvm/lib/DWARFLinker/Parallel/DWARFLinkerImpl.h`
- Purpose: declaration of the concrete linker and its per-object `LinkContext`.
- Important symbols/configuration: public setters mirror the `DWARFLinker` API; `LinkContext` owns input file state, compile/module unit lists, per-object section output, deterministic priority inputs, inter-CU flags, and `.debug_frame` scan structures (`CIELocation`, `CIERegistry`, `FrameScanResult`).
- Dependencies: `DWARFEmitterImpl`, `DWARFLinkerCompileUnit`, `DWARFLinkerTypeUnit`, string-pool mapping helpers, and public `DWARFLinker` interfaces.
- Integration role: defines the data model behind the implementation in `DWARFLinkerImpl.cpp`, especially the separation between linker-global state and per-object state.
- Risks/study notes: ownership/lifetime of `DWARFFile` references and `SectionDescriptor*` pointers matters; comments explain why CIE registry keys on raw bytes and why section descriptors remain valid.

## `sources/llvm-project/llvm/lib/DWARFLinker/Parallel/DWARFLinkerTypeUnit.cpp`
- Purpose: constructs and emits the artificial type unit used for ODR deduplicated type DIEs shared across compile units.
- Important symbols: constructor initializes a synthetic line-table prologue; `prepareDataForTreeCreation` sorts types and patches for deterministic output; `createDIETree` builds the synthetic CU DIE and patches producer/name/stmt-list/comp-dir/str-offsets attributes; `finalizeTypeEntryRec` assigns abbrevs/offsets recursively; `finishCloningAndEmit` emits line/info/pub/str_offsets/abbrev sections in parallel.
- Dependencies: `DIEGenerator`, `TypePool`, local section/patch types, and LLVM LEB128 utilities.
- Integration role: final consolidation point for all per-CU type deduplication results; emitted before ordinary CUs during final section ordering.
- Risks/study notes: determinism depends on the explicit sorting passes; patches for type strings/decl files are filtered against `getFinalDie()`, so incorrect final-definition selection would silently drop entries; `DW_AT_str_offsets_base` assumes the type unit is emitted first.

## `sources/llvm-project/llvm/lib/DWARFLinker/Parallel/DWARFLinkerTypeUnit.h`
- Purpose: declaration of `TypeUnit`, a `DwarfUnit` subclass representing the synthetic type container.
- Important symbols/configuration: `getTypePool`, `TypeUnitAccelInfo`, overridden `forEachAcceleratorRecord` and `getDebugStrIndex`, plus private helpers for tree finalization and line-table filename interning.
- Dependencies: `DWARFLinkerUnit.h`, `llvm/CodeGen/DIE.h`, `DWARFDebugLine`, and `DWARFUnit`.
- Integration role: exposes the type-deduplication result as a normal output unit so the rest of the linker can assign offsets, patch sections, and build accelerator tables uniformly.
- Risks/study notes: accelerator emission intentionally ignores non-final declaration/definition variants; `DebugStringIndexMap` access is mutex-protected here, unlike base `DwarfUnit`.

## `sources/llvm-project/llvm/lib/DWARFLinker/Parallel/DWARFLinkerUnit.cpp`
- Purpose: shared emission logic for any output unit (`CompileUnit` or `TypeUnit`): abbreviation interning/serialization, `.debug_info`, `.debug_line`, `.debug_str_offsets`, and pub accelerator emission.
- Important symbols: `assignAbbrev`, `emitAbbreviations`, `emitDebugInfo`, `emitDebugLine`, `emitDebugStringOffsetSection`, `emitPubAccelerators`, and `emitPubAcceleratorEntry`.
- Dependencies: `DWARFEmitterImpl` for `.debug_info`, `DebugLineSectionEmitter` for `.debug_line`, and section/patch helpers from the base class hierarchy.
- Integration role: factorizes output-section generation so both compile units and the artificial type unit can reuse the same mechanics.
- Risks/study notes: `.debug_info` still depends on MC/AsmPrinter instead of direct serialization; pub sections are built incrementally with placeholder length fields that later get patched.

## `sources/llvm-project/llvm/lib/DWARFLinker/Parallel/DWARFLinkerUnit.h`
- Purpose: abstract base for all output units, combining `OutputSections` management with unit-level metadata, abbrev tables, accelerator handling, and common emit helpers.
- Important symbols/configuration: unit identity/name/sysroot, `OutUnitDIE`, `IsInterconnectedCU`, abbrev storage, `AccelInfo` schema, `emitDebugInfo/Line/StringOffset/Pub*`, and `getDebugStrIndex`; `isODRLanguage` encodes which source languages participate in ODR type deduplication.
- Dependencies: `DWARFLinkerGlobalData.h`, `OutputSections.h`, LLVM DIE/DWARF support, and `IndexedValuesMap`.
- Integration role: common abstraction layer consumed by `CompileUnit`, `TypeUnit`, linker-wide accelerator generation, and final section glueing.
- Risks/study notes: `error(const Twine&)` currently routes to `GlobalData.warn`, which may be intentional or a naming mismatch; `setOutUnitDIE` computes `UnitSize` from header size plus DIE size, so cloned DIE sizes must already be correct.

## `sources/llvm-project/llvm/lib/DWARFLinker/Parallel/DebugLineSectionEmitter.h`
- Purpose: standalone `.debug_line` serializer for an already-built `DWARFDebugLine::LineTable`, used because the linker reuses LLVM’s `MCDwarfLineAddr::encode` logic.
- Important symbols: `emit`, `init`, prologue emitters for DWARF <5 and v5 formats, and `emitLineTableRows`, which drives the line-program state machine and optionally records `input-row-index -> output-sequence-start-offset` mappings for `DW_AT_LLVM_stmt_sequence` rewrites.
- Dependencies: `DWARFEmitterImpl.h`, `AddressesMap.h`, DWARF object/line-table types, MC target registry/options, and `DwarfUnit` for diagnostics and section access.
- Integration role: `DwarfUnit::emitDebugLine` delegates here; `CompileUnit::cloneAndEmitLineTable` relies on the optional row-index map to patch stmt-sequence attributes without keying on relocated addresses.
- Risks/study notes: target initialization is repeated here instead of shared with `DwarfEmitterImpl`; malformed line-table strings just warn and return from subroutines; comments note compatibility-driven duplication of `MCDwarf.cpp` logic and explain why row-index tracking is required under ICF-like address collisions.
