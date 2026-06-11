## `sources/llvm-project/llvm/lib/MCA/Context.cpp`
- Purpose: builds the default llvm-mca pipeline and owns backend hardware units. It switches between out-of-order and in-order topologies based on `MCSchedModel::isOutOfOrder()`.
- Important symbols: `Context::createDefaultPipeline`, `createInOrderPipeline`, `PipelineOptions`; hardware units `RetireControlUnit`, `RegisterFile`, `LSUnit`, `Scheduler`; stages `EntryStage`, `DispatchStage`, `ExecuteStage`, `RetireStage`, optional `MicroOpQueueStage`, or `InOrderIssueStage`.
- Dependencies/integration: consumes `STI`, `MRI`, `SourceMgr`, and `CustomBehaviour`; passes owned units into `Context` via `addHardwareUnit`, then wires stage order explicitly.
- Risks/study notes: `CustomBehaviour &CB` is unused in the out-of-order constructor path here, so custom hazard logic appears in-order-only from this subset. Queue sizes and dispatch widths come straight from `PipelineOptions`, so zero values rely on downstream stage defaults.

## `sources/llvm-project/llvm/lib/MCA/CustomBehaviour.cpp`
- Purpose: provides default no-op implementations for extension points around hazards, views, and per-instruction instrumentation.
- Important symbols: `CustomBehaviour::checkCustomHazard` returns `0` by default; `getStartViews`/`getPostInstrInfoViews`/`getEndViews` return empty vectors; `LatencyInstrument::DESC_NAME = "LATENCY"`.
- Dependencies/integration: `InstrumentManager` recognizes only the latency instrument when `EnableInstruments` is set, can override all `InstrDesc::Writes[*].Latency`, and leaves scheduling class selection unchanged via `getSchedClassID`.
- Risks/study notes: `customize()` rewrites every write latency uniformly and updates `MaxLatency`; comment notes missing subset-write customization. `createInstruments(const MCInst&)` is stubbed to empty, so actual per-instruction instrument discovery must live elsewhere.

## `sources/llvm-project/llvm/lib/MCA/HWEventListener.cpp`
- Purpose: defines the out-of-line vtable anchor for `HWEventListener`.
- Important symbols: `HWEventListener::anchor()`.
- Dependencies/integration: keeps RTTI/vtable emission centralized for listener subclasses used across stages and the pipeline.
- Risks/study notes: no logic here; behavior is entirely header/subclass-defined.

## `sources/llvm-project/llvm/lib/MCA/HardwareUnits/HardwareUnit.cpp`
- Purpose: provides the base-class virtual destructor definition for simulated hardware units.
- Important symbols: `HardwareUnit::~HardwareUnit() = default`.
- Dependencies/integration: shared ABI anchor for units like `RegisterFile`, `LSUnit`, `Scheduler`, `RetireControlUnit`.
- Risks/study notes: purely structural; useful mainly when tracing ownership and polymorphic cleanup.

## `sources/llvm-project/llvm/lib/MCA/HardwareUnits/LSUnit.cpp`
- Purpose: models load/store queue capacity and memory-ordering groups for llvm-mca’s LSU.
- Important symbols: `LSUnitBase` constructor derives queue sizes from `MCExtraProcessorInfo`; `LSUnit::dispatch` builds `MemoryGroup` dependencies; `isAvailable`, `onInstructionRetired`, `onInstructionExecuted`, `cycleEvent`.
- Dependencies/integration: consumes `Instruction` memory flags (`mayLoad`, `mayStore`, load/store barriers, `LSUTokenID`), feeds scheduler readiness and memory critical-dependency tracking.
- Risks/study notes: ordering rules are encoded by mutable group IDs (`CurrentLoadGroupID`, `CurrentStoreGroupID`, barrier variants) and `assumeNoAlias()`. Correctness depends on `Instruction` carrying an LSU token and being erased from `Groups` only once fully executed. Queue sizing falls back to processor-model buffers if user sizes are zero.

## `sources/llvm-project/llvm/lib/MCA/HardwareUnits/RegisterFile.cpp`
- Purpose: implements register renaming, physical register accounting, RAW hazard detection, partial-write handling, and move elimination.
- Important symbols: `WriteRef`, `RegisterFile::initialize`, `addRegisterFile`, `addRegisterWrite`, `removeRegisterWrite`, `collectWrites`, `checkRAWHazards`, `addRegisterRead`, `tryEliminateMoveOrSwap`, `isAvailable`.
- Dependencies/integration: tied deeply to `MCRegisterInfo`, `MCSchedModel` extra register-file metadata, `Instruction` read/write states, and `MCSubtargetInfo::getReadAdvanceCycles`. Dispatch and retire stages call into it on write creation/execution/removal.
- Risks/study notes: this is one of the core accuracy components. Subregister/superregister propagation, `RenameAs`, `AliasRegID`, zero-register tracking, and negative read-advance handling are subtle. Move elimination only supports very constrained patterns. Overlapping non-default register files emit warnings and may reduce modeling accuracy.

## `sources/llvm-project/llvm/lib/MCA/HardwareUnits/ResourceManager.cpp`
- Purpose: tracks processor resource units/groups, buffer reservations, dispatch hazards, selection strategy, and per-cycle release.
- Important symbols: `ResourceStrategy`, `DefaultResourceStrategy`, `ResourceState`, `ResourceManager::checkAvailability`, `issueInstructionImpl`, `fastIssueInstruction`, `cycleEvent`, `reserveBuffers`, `releaseBuffers`.
- Dependencies/integration: built from `MCSchedModel` resource tables and masks from `computeProcResourceMasks`; used by `Scheduler` and `InOrderIssueStage` to model issue/dispatch resource pressure.
- Risks/study notes: partially overlapping groups are handled with a two-phase selection algorithm and temporary `AvailableUnits`; that logic is correctness-sensitive. BufferSize semantics matter: `-1` means unbuffered/out-of-order resource, `0` is dispatch hazard, `>0` buffered. Group/resource masks must stay consistent with `Support.cpp`.

## `sources/llvm-project/llvm/lib/MCA/HardwareUnits/RetireControlUnit.cpp`
- Purpose: simulates reorder-buffer style retirement for out-of-order cores.
- Important symbols: constructor pulls ROB size and max retire width from `MCExtraProcessorInfo`; `dispatch` reserves slots and returns a token; `onInstructionExecuted` marks tokens complete; `consumeCurrentToken` retires and frees slots.
- Dependencies/integration: used by `DispatchStage` to allocate ROB space and by `RetireStage` to retire executed instructions in order.
- Risks/study notes: queue is a circular buffer sized at `2 * NumROBEntries`; `NumSlots` uses normalized micro-op count, so multi-uop instructions can consume multiple queue entries. In-order processors are rejected by assertion.

## `sources/llvm-project/llvm/lib/MCA/HardwareUnits/Scheduler.cpp`
- Purpose: manages out-of-order instruction state transitions (`WaitSet`, `PendingSet`, `ReadySet`, `IssuedSet`) and couples them to resources and LSU dependencies.
- Important symbols: `Scheduler::dispatch`, `select`, `issueInstruction`, `issueInstructionImpl`, `promoteToPendingSet`, `promoteToReadySet`, `updateIssuedSet`, `cycleEvent`, `mustIssueImmediately`.
- Dependencies/integration: delegates structural hazards to `ResourceManager`, memory hazards to `LSUnit`, and instruction-local readiness to `Instruction`. `ExecuteStage` is the main caller.
- Risks/study notes: readiness is split into dispatch-ready, operand-ready, and memory-ready. Zero-latency or must-issue-immediately instructions bypass normal ready-queue behavior. Pressure analysis reuses transient state like `BusyResourceUnits` and `NumDispatchedToThePendingSet`.

## `sources/llvm-project/llvm/lib/MCA/IncrementalSourceMgr.cpp`
- Purpose: maintains a recyclable staged instruction source and simple cache statistics.
- Important symbols: `clear`, `updateNext`, debug-only `printStatistic`.
- Dependencies/integration: owns `Staging`, `InstStorage`, `TotalCounter`, `EOS`, and optional `InstFreedCB`; used by incremental/front-end source feeding.
- Risks/study notes: `updateNext()` resets and optionally returns instructions to a recycler callback after popping from `Staging`. `printStatistic()` assumes `TotalCounter` reflects issued instructions, and reports an error if the accounting goes backward.

## `sources/llvm-project/llvm/lib/MCA/InstrBuilder.cpp`
- Purpose: translates `MCInst` plus scheduling metadata into reusable `InstrDesc` objects and concrete `Instruction` instances.
- Important symbols: `initializeUsedResources`, `computeMaxLatency`, `verifyOperands`, `populateWrites`, `populateReads`, `getVariantSchedClassID`, `createInstrDescImpl`, `getOrCreateInstrDesc`, `createInstruction`, `hashMCInst`.
- Dependencies/integration: consumes `MCSubtargetInfo`, `MCInstrInfo`, `MCRegisterInfo`, `MCInstrAnalysis`, and `InstrumentManager`. Produces descriptors that drive every downstream unit.
- Risks/study notes: several operand-order assumptions are explicitly documented and target-sensitive. Resource derivation mirrors TableGen expansion logic, including super-resource correction and partially overlapping groups. Descriptor caching differs for recyclable `(opcode, schedclass)` instructions vs. variant/variadic hashed instances. Calls/returns are intentionally approximated.

## `sources/llvm-project/llvm/lib/MCA/Instruction.cpp`
- Purpose: implements runtime state machines for reads, writes, and instructions as they progress through dispatch, pending, ready, executing, and executed phases.
- Important symbols: `WriteState::onInstructionIssued`, `addUser`, `cycleEvent`; `ReadState::writeStartEvent`, `cycleEvent`; `Instruction::dispatch`, `execute`, `forceExecuted`, `updateDispatched`, `updatePending`, `cycleEvent`, `computeCriticalRegDep`, `reset`.
- Dependencies/integration: driven by `RegisterFile`, `Scheduler`, LSU, and stages; carries per-instruction hazards, latency countdowns, and critical dependency metadata.
- Risks/study notes: `UNKNOWN_CYCLES` and negative cycle counts matter for read-advance and partial-write timing. `reset()` deliberately preserves descriptor-backed nontrivial fields, which is important for instruction recycling.

## `sources/llvm-project/llvm/lib/MCA/Pipeline.cpp`
- Purpose: orchestrates ordered stage execution across cycles and propagates listener events.
- Important symbols: `run`, `runCycle`, `appendStage`, `addEventListener`, `notifyCycleBegin`, `notifyCycleEnd`, `hasWorkToProcess`.
- Dependencies/integration: stages are linked via `setNextInSequence`; pipeline handles pause/resume via `InstStreamPause` and stage `cycleResume`.
- Risks/study notes: cycle start runs in reverse stage order, then fetching/execution proceeds from the first stage, then cycle end runs forward. Paused state suppresses cycle-begin notification and changes startup behavior.

## `sources/llvm-project/llvm/lib/MCA/Stages/DispatchStage.cpp`
- Purpose: models out-of-order dispatch/rename, including PRF allocation, ROB allocation, dependency registration, and dispatch-width grouping.
- Important symbols: `checkPRF`, `checkRCU`, `canDispatch`, `dispatch`, `cycleStart`, `isAvailable`.
- Dependencies/integration: uses `RegisterFile`, `RetireControlUnit`, `MCSubtargetInfo`; hands instructions to the scheduler/execute stage after creating reads/writes and possibly eliminating optimizable moves.
- Risks/study notes: large multi-uop instructions can span cycles via `CarryOver`. Eliminated moves skip read dependency setup but still affect write mappings. Dispatch-group boundaries honor `BeginGroup`/`EndGroup` and dispatch width.

## `sources/llvm-project/llvm/lib/MCA/Stages/EntryStage.cpp`
- Purpose: fetch/source stage that materializes `Instruction` objects from `SourceMgr` and feeds them into the pipeline.
- Important symbols: `getNextInstruction`, `execute`, `cycleStart`, `cycleResume`, `cycleEnd`, `hasWorkToComplete`.
- Dependencies/integration: wraps `SourceRef` into owned `Instruction` instances, stores them in `Instructions`, and reclaims retired ones incrementally.
- Risks/study notes: `peekNext()` provides descriptor/source index while `updateNext()` advances the source manager. Retirement compaction is delayed until at least half the vector is retired.

## `sources/llvm-project/llvm/lib/MCA/Stages/ExecuteStage.cpp`
- Purpose: owns the out-of-order hardware scheduler interface and emits issue/execute/resource/buffer/pressure events.
- Important symbols: `isAvailable`, `execute`, `issueInstruction`, `issueReadyInstructions`, `cycleStart`, `cycleEnd`, `handleInstructionEliminated`, `notifyReservedOrReleasedBuffers`.
- Dependencies/integration: wraps `Scheduler`, translates `Scheduler::Status` to `HWStallEvent`, and forwards executed instructions to the retire stage.
- Risks/study notes: eliminated instructions are forced through synthetic pending/ready/issued/executed events without real scheduling. Backpressure reporting only triggers when enabled and when dispatch outpaces issue or a token stall occurred.

## `sources/llvm-project/llvm/lib/MCA/Stages/InOrderIssueStage.cpp`
- Purpose: implements the in-order pipeline backend, combining register hazards, resource hazards, LSU ordering, custom hazards, bandwidth carryover, and retirement.
- Important symbols: `StallInfo`, `canExecute`, `tryIssue`, `updateIssuedInst`, `updateCarriedOver`, `retireInstruction`, `cycleStart`, `cycleEnd`.
- Dependencies/integration: uses `RegisterFile`, `ResourceManager`, `CustomBehaviour`, `LSUnitBase`, and `Instruction` state transitions directly instead of a separate scheduler/RCU.
- Risks/study notes: this file encodes most in-order policy. `LastWriteBackCycle` enforces ordered writeback for instructions without `RetireOOO`. `CarryOver` handles multi-uop instructions crossing issue-width boundaries. Custom hazards are only visible here in this subset.

## `sources/llvm-project/llvm/lib/MCA/Stages/InstructionTables.cpp`
- Purpose: emits theoretical instruction resource usage without running the dynamic pipeline.
- Important symbols: `InstructionTables::execute`, `UsedResources`.
- Dependencies/integration: reads `InstrDesc::Resources`, expands groups into individual `ResourceRef`/`ReleaseAtCycles` distributions, and sends a fake `HWInstructionIssuedEvent`.
- Risks/study notes: distribution across group members is uniform and static; it is not the same as dynamic scheduler choice. Useful for table/report generation rather than timing simulation.

## `sources/llvm-project/llvm/lib/MCA/Stages/MicroOpQueueStage.cpp`
- Purpose: models an intermediate micro-op queue/decoder throughput stage between fetch and dispatch.
- Important symbols: constructor parameters `Size`, `IPC`, `ZeroLatencyStage`; `execute`, `moveInstructions`, `cycleStart`, `cycleEnd`.
- Dependencies/integration: buffers `InstRef` objects in a circular queue and enforces both queue capacity and max-per-cycle insertion rate.
- Risks/study notes: movement timing depends on `IsZeroLatencyStage`: either at cycle start or cycle end. Queue slots are consumed in normalized-uop units, so ring-buffer indexing must stay aligned with instruction micro-op counts.

## `sources/llvm-project/llvm/lib/MCA/Stages/RetireStage.cpp`
- Purpose: final out-of-order stage that retires completed instructions, frees PRF entries, and releases LSU queue entries.
- Important symbols: `cycleStart`, `cycleEnd`, `execute`, `notifyInstructionRetired`.
- Dependencies/integration: consumes executed instructions from `ExecuteStage`, marks RCU tokens executed, then retires in order subject to `MaxRetirePerCycle`.
- Risks/study notes: retirement frees registers only after `PRF.onInstructionExecuted` has already established writeback state in `execute()`. Memory instructions also release LSU queue slots here.

## `sources/llvm-project/llvm/lib/MCA/Stages/Stage.cpp`
- Purpose: defines the common stage base destructor, listener registration, and pause error type anchor.
- Important symbols: `Stage::~Stage`, `addListener`, `InstStreamPause::ID`.
- Dependencies/integration: all pipeline stages inherit this and share listener/event plumbing.
- Risks/study notes: no execution logic here; sequencing comes from `Pipeline` and derived stages.

## `sources/llvm-project/llvm/lib/MCA/Support.cpp`
- Purpose: shared utilities for resource masks, fractional release timing, and throughput estimation.
- Important symbols: `ReleaseAtCycles::operator+=`, `computeProcResourceMasks`, debug `dumpProcResourceMasks`, `computeBlockRThroughput`.
- Dependencies/integration: resource mask layout underpins `InstrBuilder` and `ResourceManager`; throughput helper is for analysis/reporting.
- Risks/study notes: resource masks assign unique bits first to units then to groups, with groups OR-ing member bits plus their own tag bit. Many other files assume this exact encoding.

## `sources/llvm-project/llvm/lib/MCA/View.cpp`
- Purpose: vtable anchor for `View`.
- Important symbols: `View::anchor()`.
- Dependencies/integration: supports polymorphic report/view classes used by custom behaviour and analysis output.
- Risks/study notes: structural only.

## `sources/llvm-project/llvm/lib/ObjCopy/Archive.cpp`
- Purpose: applies objcopy transformations to each archive member and rewrites regular or thin archives.
- Important symbols: `createNewArchiveMembers`, internal `deepWriteArchive`, `executeObjcopyOnArchive`.
- Dependencies/integration: uses `MultiFormatConfig`, `executeObjcopyOnBinary`, `NewArchiveMember`, `writeArchive`, and `FileOutputBuffer` for thin-member materialization.
- Risks/study notes: errors are wrapped with archive/member context. For thin archives, member buffers are both kept in memory and then written back to disk paths named by `MemberName`.

## `sources/llvm-project/llvm/lib/ObjCopy/Archive.h`
- Purpose: declares the archive-member transformation entry point for objcopy.
- Important symbols: `createNewArchiveMembers(const MultiFormatConfig&, const object::Archive&)`.
- Dependencies/integration: ties archive handling to the multi-format objcopy configuration layer.
- Risks/study notes: header is narrow; actual archive semantics are all in `Archive.cpp`.

## `sources/llvm-project/llvm/lib/ObjCopy/CMakeLists.txt`
- Purpose: builds `LLVMObjCopy` and groups source/header files for IDE organization.
- Important symbols/configuration: `add_llvm_component_library(LLVMObjCopy ...)`, `ADDITIONAL_HEADER_DIRS`, `DEPENDS intrinsics_gen`, `LINK_COMPONENTS BinaryFormat Object Support MC`.
- Dependencies/integration: enumerates all format-specific objcopy sources (COFF, ELF, MachO, wasm, XCOFF, DXContainer) into one component library.
- Risks/study notes: source groups are cosmetic; the real build linkage is the component library declaration. New source files must be added here to participate in the library.

## `sources/llvm-project/llvm/lib/ObjCopy/COFF/COFFObjcopy.cpp`
- Purpose: performs COFF/PE-specific objcopy transformations on the in-memory `coff::Object`.
- Important symbols: `handleArgs`, `addSection`, `addGnuDebugLink`, `flagsToCharacteristics`, `dumpSection`, `executeObjcopyOnBinary`.
- Dependencies/integration: coordinates `CommonConfig`, `COFFConfig`, `COFFReader`, `COFFWriter`, PE/COFF constants, CRC for `.gnu_debuglink`, and section/symbol mutation APIs on `Object`.
- Risks/study notes: contains much of COFF policy surface: section removal/truncation, symbol stripping rules, section-flag translation, subsystem rewrites. Behavior differs between `--only-section` and `--only-keep-debug`. Relocation-referenced symbol stripping is guarded as an error.

## `sources/llvm-project/llvm/lib/ObjCopy/COFF/COFFObject.cpp`
- Purpose: implements mutable intermediate COFF object model operations for sections and symbols.
- Important symbols: `addSymbols`, `updateSymbols`, `findSymbol`, `removeSymbols`, `markSymbols`, `addSections`, `updateSections`, `removeSections`, `truncateSections`.
- Dependencies/integration: used by reader/writer and `COFFObjcopy.cpp` as the canonical editable representation.
- Risks/study notes: `removeSections` recursively drops associative COMDAT-related sections and symbols, which is important to avoid dangling references. Maps are rebuilt after mutation; raw indices are not stable until writer finalization.

## `sources/llvm-project/llvm/lib/ObjCopy/COFF/COFFObject.h`
- Purpose: defines the in-memory COFF object schema used by objcopy.
- Important symbols: `Relocation`, `Section`, `AuxSymbol`, `Symbol`, `Object`, plus helpers `copySymbol` and `copyPeHeader`.
- Dependencies/integration: bridges LLVM object-file structs (`coff_section`, `coff_symbol32`, PE headers) with mutation-friendly containers and unique IDs.
- Risks/study notes: `StringRef` fields often alias source buffers unless `OwnedContents` is set. `UniqueId`/`TargetSectionId`/`WeakTargetSymbolId` are central to mutation safety before final raw indices are assigned.

## `sources/llvm-project/llvm/lib/ObjCopy/COFF/COFFReader.cpp`
- Purpose: deserializes a `COFFObjectFile` into the mutable `coff::Object` model.
- Important symbols: `readExecutableHeaders`, `readSections`, `readSymbols`, `setSymbolTargets`, `create`.
- Dependencies/integration: consumes LLVM COFF object APIs, understands both normal and bigobj symbol layouts, and rewrites section/symbol references into unique-ID form.
- Risks/study notes: file-symbol aux data and bigobj aux-symbol padding are handled specially. Weak symbol targets and relocations are converted from raw symbol-table indexes after the full symbol list is built.

## `sources/llvm-project/llvm/lib/ObjCopy/COFF/COFFReader.h`
- Purpose: declares the COFF reader façade.
- Important symbols: `COFFReader`, constructor from `COFFObjectFile`, `create()`.
- Dependencies/integration: internal helpers split executable headers, sections, symbols, and target-fixup passes.
- Risks/study notes: simple interface; implementation complexity is in `COFFReader.cpp`.

## `sources/llvm-project/llvm/lib/ObjCopy/COFF/COFFWriter.cpp`
- Purpose: serializes the mutable `coff::Object` back into COFF/bigobj/PE bytes.
- Important symbols: `finalizeRelocTargets`, `finalizeSymbolContents`, `finalizeSymIdxContents`, `layoutSections`, `finalizeStringTable`, `finalizeSymbolTable`, `finalize`, `writeHeaders`, `writeSections`, `writeSymbolStringTables`, `patchDebugDirectory`, `write`.
- Dependencies/integration: uses the intermediate object model, `StringTableBuilder`, PE/COFF structs, checksum utilities, and a `WritableMemoryBuffer` scratch image before writing to `raw_ostream`.
- Risks/study notes: layout/finalization order matters: raw symbol indices, relocation targets, COMDAT section defs, `.symidx` contents, headers, sections, and string table all depend on each other. Bigobj is allowed only for non-PE outputs. Debug-directory patching rewrites file offsets from RVAs after layout.

## `sources/llvm-project/llvm/lib/ObjCopy/COFF/COFFWriter.h`
- Purpose: declares the COFF serializer and its staging helpers.
- Important symbols: `COFFWriter`, `write()`, private finalize/layout/write helpers, `StrTabBuilder`.
- Dependencies/integration: writer owns output assembly but mutates the passed `Object` during finalization.
- Risks/study notes: caller should treat `Object` as finalized/consumed after writing because raw indices and section numbers are rewritten in place.

## `sources/llvm-project/llvm/lib/ObjCopy/CommonConfig.cpp`
- Purpose: implements pattern parsing for shared objcopy options.
- Important symbols: `NameOrPattern::create`, `MatchStyle::{Literal,Wildcard,Regex}`.
- Dependencies/integration: uses `GlobPattern`, `Regex`, and an error callback to downgrade bad globs into literals when desired.
- Risks/study notes: wildcard patterns may start with `!` to express negative matches. Regex patterns are normalized to full-string matches by adding `^...$` unless already present.

## `sources/llvm-project/llvm/lib/ObjCopy/ConfigManager.cpp`
- Purpose: validates shared/common objcopy options against each object-file format and returns the format-specific config view.
- Important symbols: `getELFConfig`, `getCOFFConfig`, `getMachOConfig`, `getWasmConfig`, `getXCOFFConfig`, `getDXContainerConfig`.
- Dependencies/integration: relies on `Common`, `ELF`, `COFF`, `MachO`, `Wasm`, `XCOFF`, and `DXContainer` config members and emits `invalid_argument` errors for unsupported flags.
- Risks/study notes: this is the main format-gating policy. Unsupported-option sets are hard-coded and easy to drift if new flags are added elsewhere.

## `sources/llvm-project/llvm/lib/ObjCopy/DXContainer/DXContainerObjcopy.cpp`
- Purpose: implements DXContainer-specific objcopy operations such as dumping or extracting parts and removing sections.
- Important symbols: `extractPartAsObject`, `dumpPartToFile`, `handleArgs`, `executeObjcopyOnBinary`.
- Dependencies/integration: uses `DXContainerReader`, `DXContainerWriter`, `CommonConfig`, and the DXContainer object model.
- Risks/study notes: `DXIL` and `STAT` dumped parts skip a `ProgramHeader` prefix so the output becomes standalone bitcode-like payload. `OnlySection` overrides prior remove rules by rebuilding the predicate.

## `sources/llvm-project/llvm/lib/ObjCopy/DXContainer/DXContainerObject.cpp`
- Purpose: implements simple mutation operations for the DXContainer intermediate object.
- Important symbols: `Object::removeParts`, `recomputeHeader`.
- Dependencies/integration: recalculates `Header.FileSize` and `Header.PartCount` after part removal.
- Risks/study notes: no validation beyond erase; header correctness depends on callers invoking `recomputeHeader()` after mutations.

## `sources/llvm-project/llvm/lib/ObjCopy/DXContainer/DXContainerObject.h`
- Purpose: defines the in-memory DXContainer representation.
- Important symbols: `Part`, `PartPred`, `Object`, `headerSize`, `removeParts`, `recomputeHeader`.
- Dependencies/integration: uses `object::DXContainerObjectFile`-compatible concepts and raw DXBC header structs.
- Risks/study notes: `Part::Data` and `Name` are lightweight views; ownership is external unless copied elsewhere.

## `sources/llvm-project/llvm/lib/ObjCopy/DXContainer/DXContainerReader.cpp`
- Purpose: reads a `DXContainerObjectFile` into the mutable DXContainer object model.
- Important symbols: `DXContainerReader::create`.
- Dependencies/integration: iterates `sections()`, gets part names and contents through `DataRefImpl`, and copies header metadata.
- Risks/study notes: asserts that valid part names are 4 characters. Errors from section name/content access propagate directly.

## `sources/llvm-project/llvm/lib/ObjCopy/DXContainer/DXContainerReader.h`
- Purpose: declares the DXContainer reader façade.
- Important symbols: `DXContainerReader`, constructor from `DXContainerObjectFile`, `create()`.
- Dependencies/integration: thin wrapper around the implementation file.
- Risks/study notes: no extra policy here.

## `sources/llvm-project/llvm/lib/ObjCopy/DXContainer/DXContainerWriter.cpp`
- Purpose: serializes the DXContainer intermediate object back to bytes.
- Important symbols: `finalize`, `write`.
- Dependencies/integration: computes per-part offsets from `Object::headerSize()`, writes the DXBC header, offset table, and part headers/data to `raw_ostream`.
- Risks/study notes: handles big-endian hosts by byte-swapping header, offsets, and sizes before emission. `finalize()` assumes it is called once; it asserts `Offsets` is initially empty.

## `sources/llvm-project/llvm/lib/ObjCopy/DXContainer/DXContainerWriter.h`
- Purpose: declares the DXContainer serializer.
- Important symbols: `DXContainerWriter`, `write()`, private `finalize()`, `Offsets`.
- Dependencies/integration: writes directly to the provided `raw_ostream` without a separate staging buffer.
- Risks/study notes: because offsets are cached internally, reusing the same writer object for multiple writes would violate its assumptions.
