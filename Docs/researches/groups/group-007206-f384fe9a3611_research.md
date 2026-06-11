## `sources/llvm-project/llvm/tools/llvm-mca/Views/BottleneckAnalysis.cpp`
- Purpose: implements llvm-mca’s bottleneck report by tracking backend pressure causes, building a dependency graph, ranking dependency/resource edges by cycle cost, and printing/serializing the resulting hot path.
- Important symbols: `PressureTracker` maps proc-resource masks to units/users, records per-instruction pressure (`IPI`), and accumulates `ResourcePressureDistribution`; `DependencyGraph` stores `DGNode`/`DependencyEdge`, prunes low-frequency resource edges (`<=10%` of iterations kept only if above threshold), propagates longest-path cost, and reconstructs the critical sequence; `BottleneckAnalysis` converts runtime events into register/memory/resource edges and summary counters (`BPI`).
- Dependencies: relies on `MCSchedModel`, `MCProcResourceDesc`, `HWInstructionEvent`, `HWPressureEvent`, `HWInstructionIssuedEvent`, `Instruction`, `CriticalDependency`, and support helpers like `computeProcResourceMasks()` / `getResourceStateIndex()`.
- Integration role: this is an event-driven `InstructionView`; it is fed by the pipeline simulation, finalized on the last simulated instruction, then exposed via textual report and `toJSON()`.
- Risks: heavy dependence on event ordering and on the graph remaining acyclic; loop-carried deps are expanded by triplicating source-space indices, so wrong source-index math would corrupt analysis. `SeenStallCycles` gates output, so pressure without stall events produces “no bottlenecks discovered”.
- Study notes: resource-edge cost is `resource use cycles + 2 * resource-pressure cycles`; register/memory edge cost adds base dependency cycles plus doubled pressure cycles, so pressure amplifies already-latent dependencies.

## `sources/llvm-project/llvm/tools/llvm-mca/Views/BottleneckAnalysis.h`
- Purpose: declares the bottleneck-analysis view and the two internal engines it uses: `PressureTracker` and `DependencyGraph`.
- Important symbols: `PressureTracker::ResourcePressureDistribution`, `ProcResID2Mask`, `ResIdx2ProcResID`, `ResourceUsers`, and `IPI`; `DependencyEdge::DependencyType` distinguishes register, memory, and resource edges; `DependencyGraph::finalizeGraph()` runs pruning and cost propagation; `BottleneckAnalysis::BackPressureInfo` records cycle-class totals.
- Dependencies: built on `InstructionView`, `DenseMap`, `SmallVector`, `MCInstPrinter`, `MCSchedule`, and llvm-mca event types from `View.h`/instruction classes.
- Integration role: defines the public event hooks (`onCycleEnd`, `onEvent`) that the pipeline printer uses when this view is enabled.
- Risks: `InstructionPressureInfo` members have no in-class initializers, so correctness depends on `DenseMap::try_emplace(IID)` value-initializing them to zero. Graph size is hardcoded to `S.size() * 3`, matching the loop-carried expansion scheme in the `.cpp`.
- Study notes: header comments explain the design intent well: criticality is latency plus contributed backpressure, and loop-carried deps are expanded into past/current/future slices to keep the graph DAG-shaped.

## `sources/llvm-project/llvm/tools/llvm-mca/Views/DispatchStatistics.cpp`
- Purpose: collects dispatch-stage statistics: generic stall counts, dispatched micro-op totals, and a histogram of micro-ops dispatched per cycle.
- Important symbols: `onEvent(const HWStallEvent&)` counts only generic stall kinds; `onEvent(const HWInstructionEvent&)` increments `NumDispatched` only for `Dispatched` events using `HWInstructionDispatchedEvent::MicroOpcodes`; `printDispatchHistogram()` and `printDispatchStalls()` format human-readable summaries; `toJSON()` exports stall counters only.
- Dependencies: depends on event enums in `HWStallEvent` / `HWInstructionEvent` and `llvm::format` for rounded percentages.
- Integration role: optional hardware-stats view added by `llvm-mca.cpp` when `-dispatch-stats` or umbrella options are enabled.
- Risks: JSON omits the per-cycle dispatch histogram, so text and JSON outputs are not feature-equivalent.
- Study notes: `NumCycles` is incremented in the header’s `onCycleBegin()`, while histogram binning happens in `onCycleEnd()`, so cycle accounting assumes both callbacks are delivered consistently.

## `sources/llvm-project/llvm/tools/llvm-mca/Views/DispatchStatistics.h`
- Purpose: declares a lightweight `View` for dispatch pressure/stall statistics.
- Important symbols: `HWStalls` is sized to `HWStallEvent::LastGenericEvent`; `DispatchGroupSizePerCycle` is a `std::map<unsigned, unsigned>` histogram; `updateHistograms()` bins the current cycle then resets `NumDispatched`.
- Dependencies: `llvm/MCA/View.h` for the event interface, `SmallVector` for stall counters, and `<map>` for stable ordered histogram output.
- Integration role: plugged into the normal out-of-order simulation pipeline; its `printView()` emits stalls first, then the dispatch histogram.
- Risks: only “generic” stall events are stored; any target-specific/custom stall categories outside that range are ignored by design.
- Study notes: constructor zero-initializes counters and allocates the stall vector to enum size, so adding new generic stall kinds upstream changes the storage contract here automatically.

## `sources/llvm-project/llvm/tools/llvm-mca/Views/InstructionInfoView.cpp`
- Purpose: prints per-instruction static scheduling/encoding metadata and exports a reduced JSON form of the same data.
- Important symbols: `getComment()` extracts inline `/* ... */` or `//...` comments from `MCInst::getLoc()` source text; `collectData()` resolves variant sched classes, computes micro-ops/latency/throughput/load-store flags, optional bypass/resource/opcode fields, and uses `InstrumentManager` when instruments override scheduling; `printView()` builds a columnar table with optional full-info, barrier, and encoding columns.
- Dependencies: `MCInstrInfo`, `MCSubtargetInfo`, `MCSchedModel`, `CodeEmitter`, `Instruction`, `InstrumentManager`, `enumerate/zip`, `formatted_raw_ostream`, and JSON support.
- Integration role: shared between instruction-table mode and normal simulation mode; in table mode it can print richer resource/bypass/opcode detail.
- Risks: comment parsing is intentionally narrow and tied to source-location strings; `#` comments are explicitly unsupported. JSON omits several text-only fields such as resources, opcode name, encodings, and barrier markers.
- Study notes: latency is adjusted twice in different modes: base latency adds forwarding delay, while `Bypass` subtracts bypass delay for the full-info table.

## `sources/llvm-project/llvm/tools/llvm-mca/Views/InstructionInfoView.h`
- Purpose: declares the instruction-info view and its storage for computed per-instruction metadata.
- Important symbols: `InstructionInfoViewData` holds uops, latency, bypass, optional reciprocal throughput, load/store/side-effect flags, opcode name, and formatted resource string; constructor wires in `MCInstrInfo`, `CodeEmitter`, lowered `Instruction` objects, barrier/full-info/encoding toggles, and instrumentation mappings.
- Dependencies: extends `InstructionView`; depends on `CodeEmitter`, `CustomBehaviour` instrumentation types, `MCInstrInfo`, `MCInstPrinter`, and `DenseMap<const MCInst*, SmallVector<Instrument*>>`.
- Integration role: bridges parsed `MCInst` source to lowered `mca::Instruction` plus instrumentation-aware scheduling-class selection.
- Risks: stores `ArrayRef<UniqueInst>` and references to instrumentation maps owned elsewhere, so lifetime must outlive the view. `RThroughput` defaults to `0.0` inside an `optional`, so callers must distinguish “missing” from literal zero carefully.
- Study notes: the view is one of the few places where raw MC-layer instruction descriptions and lowered mca-layer instructions are both consulted.

## `sources/llvm-project/llvm/tools/llvm-mca/Views/InstructionView.cpp`
- Purpose: provides the common printable/serializable instruction-sequence functionality used by many llvm-mca views.
- Important symbols: `printInstructionString()` renders an `MCInst` via `MCInstPrinter`, caches it in mutable `InstructionString`, and trims leading whitespace; `toJSON()` serializes the source instruction list as strings.
- Dependencies: `MCInst`, `MCInstPrinter`, `MCSubtargetInfo`, and `raw_string_ostream`.
- Integration role: base implementation reused by summary/bottleneck/resource/timeline/instruction-info views to show original instruction text consistently.
- Risks: returned `StringRef` points into mutable internal storage and is invalidated by the next call; callers must consume/copy immediately.
- Study notes: the destructor is out-of-line (`= default`) to anchor the vtable in this TU.

## `sources/llvm-project/llvm/tools/llvm-mca/Views/InstructionView.h`
- Purpose: declares the abstract base for views that need source instruction context plus an instruction printer.
- Important symbols: stores `STI`, `MCIP`, source `ArrayRef<MCInst>`, and mutable print buffers; exposes `printInstructionString()`, `getSubTargetInfo()`, `getInstPrinter()`, `getSource()`, and a default `toJSON()`.
- Dependencies: derives from `llvm::mca::View`; includes `llvm/Support/JSON.h`.
- Integration role: central convenience layer under several llvm-mca views; `llvm-mca.cpp` also adds a raw `InstructionView` directly when JSON output is requested.
- Risks: base `printView()` is a no-op, so subclasses must override it for text output. Like the `.cpp`, string lifetime is ephemeral.
- Study notes: this class is purely about source-facing presentation; it does not own simulation data structures.

## `sources/llvm-project/llvm/tools/llvm-mca/Views/RegisterFileStatistics.cpp`
- Purpose: tracks physical-register-file usage and move-elimination behavior during simulation.
- Important symbols: constructor sizes `PRFUsage`/`MoveElimInfo` from `MCExtraProcessorInfo`; `updateRegisterFileUsage()` accumulates current/total/max mappings per file; `updateMoveElimInfo()` inspects optimized moves, eliminated writes, and zero-propagating moves; `onEvent()` updates usage on `Dispatched` and frees mappings on `Retired`; `onCycleEnd()` folds per-cycle elimination counts into totals/max.
- Dependencies: `MCSubtargetInfo`, `MCSchedModel`, `MCExtraProcessorInfo`, `MCRegisterFileDesc`, and lowered `Instruction`/`WriteState`/`ReadState`.
- Integration role: optional statistics view enabled by `-register-file-stats`; useful only on targets that model extra processor info/register files.
- Risks: move-elimination accounting uses `Inst.getDefs()[0].getRegisterFileID()` for every def/use pair, assuming all defs map to the same register file. Targets without extra processor info collapse to a single default bucket.
- Study notes: retirement frees physical regs from event payload `FreedPhysRegs`, but dispatched usage comes from `UsedPhysRegs`, so consistency depends on pipeline event producers.

## `sources/llvm-project/llvm/tools/llvm-mca/Views/RegisterFileStatistics.h`
- Purpose: declares the register-file statistics view and its two internal accumulator structs.
- Important symbols: `RegisterFileUsage` tracks total/max/current mappings; `MoveEliminationInfo` tracks candidate, eliminated, zero-propagating, and per-cycle maxima; `PRFUsage` / `MoveElimInfo` are parallel vectors indexed by register file.
- Dependencies: `MCSubtargetInfo`, `View`, `SmallVector`, and mca `Instruction`.
- Integration role: text-only diagnostics view; `isSerializable()` returns false.
- Risks: no JSON path means downstream consumers cannot obtain this data programmatically without parsing text.
- Study notes: comments document the “default register file at index 0” convention that shapes both constructor sizing and printed output.

## `sources/llvm-project/llvm/tools/llvm-mca/Views/ResourcePressureView.cpp`
- Purpose: observes issue events to accumulate average processor-resource usage per instruction and per iteration.
- Important symbols: constructor filters sched-model resources down to leaf units (no groups, no zero-unit resources), builds `Resource2VecIndex`, and prepopulates `CommonResourceUsage`; `onEvent()` records per-instruction and aggregate `ReleaseAtCycles`; `printResourcePressurePerIter()` and `printResourcePressurePerInst()` emit aligned tables; `toJSON()` exports sparse nonzero usages.
- Dependencies: `InstructionView`, `MCSchedModel`, `HWInstructionIssuedEvent`, `ReleaseAtCycles`, `ResourceRef`, `formatted_raw_ostream`, and `llvm::countr_zero`.
- Integration role: one of llvm-mca’s default views; works in both instruction-table and normal simulation modes.
- Risks: `Executions` is inferred from `LastInstructionIdx / Source.size() + 1`; if no dispatch/issue events occurred, averages may be misleading. Text emission in `printResourcePressurePerInst()` flushes and clears the buffer each row, unlike most other views.
- Study notes: the data structure is intentionally sparse at the per-instruction level, with sorted insertion by `ResourceIdx` to preserve column order.

## `sources/llvm-project/llvm/tools/llvm-mca/Views/ResourcePressureView.h`
- Purpose: declares the resource-pressure view and its sparse storage for per-resource cycle usage.
- Important symbols: `LastInstructionIdx`, `Resource2VecIndex`, `ResourceReleaseAtCycles`, `ResourceUsage`, `CommonResourceUsage`, and `NumResourceUnits`; public API is just constructor, `onEvent()`, `printView()`, and `toJSON()`.
- Dependencies: extends `InstructionView`; uses `DenseMap`, `MCInstPrinter`, `JSON`, and mca `ReleaseAtCycles`.
- Integration role: translates low-level issued-resource events into user-facing tables keyed by instruction order and resource-unit columns.
- Risks: only leaf-unit resources are represented; grouped resources are intentionally flattened away, so consumers must not expect one column per scheduling-model entry.
- Study notes: header comments clarify that printed values are average resource cycles consumed per instruction, not occupancy percentages.

## `sources/llvm-project/llvm/tools/llvm-mca/Views/RetireControlUnitStatistics.cpp`
- Purpose: reports retire throughput per cycle and ROB occupancy statistics.
- Important symbols: constructor picks `TotalROBEntries` from `MicroOpBufferSize` or `MCExtraProcessorInfo::ReorderBufferSize`; `onEvent()` increments in-use entries on dispatch by dispatched micro-op count and decrements on retire by descriptor `NumMicroOps`; `onCycleEnd()` bins retired-instruction histogram and updates occupancy maxima/averages.
- Dependencies: `HWInstructionDispatchedEvent`, `Instruction::getDesc().NumMicroOps`, `MCSchedModel`, `MCExtraProcessorInfo`, and `llvm::format`.
- Integration role: optional out-of-order statistics view enabled by `-retire-stats`.
- Risks: dispatch and retire use two different sources for micro-op count (`event.MicroOpcodes` vs descriptor `NumMicroOps`); correctness assumes they match model behavior. Average ROB usage truncates to `unsigned`.
- Study notes: the view treats ROB usage as a cycle-sampled occupancy measure, not as a precise time-weighted queue model.

## `sources/llvm-project/llvm/tools/llvm-mca/Views/RetireControlUnitStatistics.h`
- Purpose: declares the retire-control-unit statistics view.
- Important symbols: `RetiredPerCycle` histogram and counters for retired instructions, cycles, total ROB size, current entries, max entries, and cumulative entries.
- Dependencies: `MCSchedule.h`, `View`, and `<map>`.
- Integration role: text-only reporting hook under llvm-mca’s hardware-stats options.
- Risks: `isSerializable()` is false, so JSON output does not include retire stats even when the view is active.
- Study notes: header examples show the intended interpretation: retirement width distribution plus ROB fullness.

## `sources/llvm-project/llvm/tools/llvm-mca/Views/SchedulerStatistics.cpp`
- Purpose: gathers scheduler issue-width statistics and scheduler/buffer occupancy.
- Important symbols: constructor pulls `LQResourceID`/`SQResourceID` from extra processor info and sizes `Usage` for all proc resources; `onEvent()` counts issued micro-ops, special-cases load/store queue occupancy on dispatch/executed events, and relies on `MostRecentLoadDispatched` / `MostRecentStoreDispatched` to avoid double-counting per source index; `onReservedBuffers()` / `onReleasedBuffers()` maintain occupancy for all other buffered resources; `updateHistograms()` samples occupancy and bins issue width.
- Dependencies: `MCSubtargetInfo`, `MCSchedModel`, `MCExtraProcessorInfo`, mca event callbacks for reserved/released buffers, and formatted/colorized output.
- Integration role: optional stats view that reflects scheduler pressure and queue fullness during backend simulation.
- Risks: file comment explicitly documents a design coupling to LSUnit semantics: it assumes LQ/SQ slots are reserved at dispatch and released at execute. If LSUnit changes, this view can drift without compile-time failure.
- Study notes: color policy in `printSchedulerUsage()` highlights near-full average occupancy in yellow and maxed-out buffers in red.

## `sources/llvm-project/llvm/tools/llvm-mca/Views/SchedulerStatistics.h`
- Purpose: declares the scheduler statistics view.
- Important symbols: `BufferUsage` tracks live/max/cumulative slots, `IssueWidthPerCycle` is an ordered histogram, and `Usage` is indexed by processor-resource ID.
- Dependencies: `MCSubtargetInfo`, `View`, `SmallVector`, and `<map>`.
- Integration role: consumes both instruction events and buffer reservation/release callbacks, making it broader than views that only listen to instruction lifecycle transitions.
- Risks: load/store queues are tracked separately from generic buffered resources, so consumers extending event producers must preserve that contract.
- Study notes: `onCycleBegin()` increments `NumCycles`, while `onCycleEnd()` snapshots usage and resets `NumIssued`, matching the same begin/end cadence used by other stats views.

## `sources/llvm-project/llvm/tools/llvm-mca/Views/SummaryView.cpp`
- Purpose: computes the high-level performance summary: iterations, total instructions, cycles, uOps/cycle, IPC, dispatch width, and block reciprocal throughput.
- Important symbols: constructor precomputes resource-mask mappings; `onEvent()` tracks last dispatched instruction index and, on retirement of iteration-0 instructions only, accumulates per-block micro-op count and per-resource cycle usage from `InstrDesc::Resources`; `collectData()` derives display values, including `computeBlockRThroughput()`.
- Dependencies: `MCSchedModel`, `MCInst`, `Instruction`, `InstrDesc`, `computeProcResourceMasks()`, `getResourceStateIndex()`, and `computeBlockRThroughput()`.
- Integration role: default llvm-mca overview view unless explicitly disabled.
- Risks: per-block resource/uop counts are learned only from first-iteration retire events; this is efficient, but correctness assumes the loop body is stable across iterations and fully retires. Division by `TotalCycles` is unchecked in `collectData()`.
- Study notes: `DispatchWidth` uses the CLI override when nonzero, otherwise model `IssueWidth`, so this summary reflects simulation overrides.

## `sources/llvm-project/llvm/tools/llvm-mca/Views/SummaryView.h`
- Purpose: declares the summary view and its cached state.
- Important symbols: `DisplayValues` groups the printed/serialized metrics; `ProcResourceUsage`, `ProcResourceMasks`, and `ResIdx2ProcResID` support block throughput computation.
- Dependencies: `MCSchedule.h`, `View`, and `raw_ostream`.
- Integration role: lightweight accumulation view that needs only cycle-end callbacks and a subset of retire/dispatch events.
- Risks: serialization key is `"TotaluOps"` while text says “Total uOps”; downstream consumers must match JSON spelling exactly.
- Study notes: header comments emphasize throughput rather than latency; this view is meant as the fastest coarse read of a run.

## `sources/llvm-project/llvm/tools/llvm-mca/Views/TimelineView.cpp`
- Purpose: records per-instruction lifecycle timing and renders both a cycle-by-cycle timeline and averaged wait-time breakdowns.
- Important symbols: constructor sizes `Timeline`, `WaitTime`, and `UsedBuffer`; `onReservedBuffers()` records the smallest associated buffered resource for each source instruction; `onEvent()` fills `CycleDispatched/Ready/Issued/Executed/Retired`, updates aggregated wait-time components on retirement, and tracks `LastCycle`; `printTimelineViewEntry()` emits `D`, `=`, `e`, `E`, `-`, `R`; `printAverageWaitTimes()` aggregates per-source and total wait metrics; `toJSON()` exports the lifecycle tuples.
- Dependencies: `InstructionView`, `MCSchedModel`, `formatted_raw_ostream`, and event sequencing from the backend pipeline.
- Integration role: optional visualization view enabled by `-timeline`, useful for understanding queue wait versus execution versus retire lag.
- Risks: retirement past `timeline-max-cycles` leaves `CycleRetired` at zero and truncates output; JSON stops at the first such truncated entry. Buffer-color heuristics depend on `UsedBuffer` being populated by reservation callbacks for the corresponding instruction.
- Study notes: wait-time column `[2]` isolates scheduler-queue time after operands are ready, which is the cleanest built-in signal of pure resource contention.

## `sources/llvm-project/llvm/tools/llvm-mca/Views/TimelineView.h`
- Purpose: declares the timeline view and documents the display semantics in detail.
- Important symbols: `TimelineViewEntry`, `WaitTimeEntry`, `UsedBuffer`, and `DisplayChar`; public API includes event hooks plus `printTimeline()` and `printAverageWaitTimes()`.
- Dependencies: extends `InstructionView`; uses `FormattedStream`, `JSON`, and raw MC interfaces.
- Integration role: pairs source instructions with simulation-state transitions across potentially multiple iterations.
- Risks: `CycleDispatched` uses signed `int` with `-1` as sentinel while the rest are unsigned, so callers must respect that asymmetry. `UsedBuffer` stores `<resourceID, BufferSizer>` with a typo in comment/name but consistent code usage.
- Study notes: the header is the best reference for interpreting the glyph timeline and the meaning of each wait-time metric.

## `sources/llvm-project/llvm/tools/llvm-mca/llvm-mca.cpp`
- Purpose: main driver for llvm-mca; parses CLI options, builds target/MC context, parses analysis and instrumentation regions, lowers `MCInst` to `mca::Instruction`, constructs simulation or instruction-table pipelines, attaches views, runs them, and prints text or JSON.
- Important symbols/config: many `cl::opt` flags control target (`-march`, `-mtriple`, `-mcpu`, `-mattr`), simulation sizing (`-iterations`, `-dispatch`, queue/register sizes), view selection (`-all-views`, `-all-stats`, `-timeline`, `-resource-pressure`, `-instruction-info`, `-bottleneck-analysis`), and tolerance for unsupported input (`-skip-unsupported-instructions`). `processViewOptions()` applies umbrella toggles with last-occurrence precedence; `PipelineOptions` wires simulation overrides, including `EnableBottleneckAnalysis`.
- Dependencies: broad MC/MCA stack including `CodeRegionGenerator`, `InstrumentManager`, `InstrBuilder`, `Context`, `Pipeline`, `EntryStage`, `InstructionTables`, `PipelinePrinter`, target-specific `CustomBehaviour`, `InstrPostProcess`, and all bundled views.
- Integration role: orchestration layer for the whole tool. It decides between two flows: instruction-table mode (single-iteration entry stage + `InstructionTables`) and backend-simulation mode (default pipeline + selected views).
- Risks: several behaviors depend on runtime target support: no sched model exits hard; custom behaviour/instrument manager/post-process are optional and fall back to defaults; dropped instructions under `-skip-unsupported-instructions` reduce accuracy but analysis continues. JSON/text feature parity varies because some views are non-serializable or serialize only subsets.
- Study notes: `CircularSourceMgr` iteration count is `1` when printing instruction tables, otherwise CLI `Iterations`; bottleneck analysis only runs on out-of-order targets and warns otherwise.

## `sources/llvm-project/llvm/tools/llvm-microsoft-demangle-fuzzer/CMakeLists.txt`
- Purpose: build script for a libFuzzer target plus a dummy-main fallback target.
- Important symbols/config: `LLVM_LINK_COMPONENTS` includes `Demangle`, `FuzzerCLI`, and `Support`; `add_llvm_fuzzer()` builds `llvm-microsoft-demangle-fuzzer` from the real fuzz target plus `DUMMY_MAIN DummyDemanglerFuzzer.cpp`.
- Dependencies: relies on LLVM’s fuzzer CMake helpers and the demangler library.
- Integration role: makes the fuzzer buildable both with libFuzzer and in standalone test mode.
- Risks: link components are minimal; any new demangler dependencies must be reflected here or link failures will surface.
- Study notes: the `DUMMY_MAIN` pattern is standard LLVM fuzzing infrastructure for running corpus inputs without libFuzzer.

## `sources/llvm-project/llvm/tools/llvm-microsoft-demangle-fuzzer/DummyDemanglerFuzzer.cpp`
- Purpose: standalone executable entrypoint for the Microsoft demangler fuzzer.
- Important symbols: declares `extern "C" int LLVMFuzzerTestOneInput(...)` and forwards argv-driven corpus execution to `llvm::runFuzzerOnInputs`.
- Dependencies: only `llvm/FuzzMutate/FuzzerCLI.h` plus the fuzz target symbol from the companion `.cpp`.
- Integration role: enables non-libFuzzer build/test execution for CI or local sanity checks.
- Risks: none in logic; it is a thin adapter.
- Study notes: useful when studying LLVM fuzzers because it shows how corpus replay is wired without sanitizer/fuzzer runtime.

## `sources/llvm-project/llvm/tools/llvm-microsoft-demangle-fuzzer/llvm-microsoft-demangle-fuzzer.cpp`
- Purpose: fuzz target for `llvm::microsoftDemangle`.
- Important symbols: `LLVMFuzzerTestOneInput` copies arbitrary bytes into a `std::string`, calls `microsoftDemangle()` with null allocator/state arguments, and `free()`s the returned C string.
- Dependencies: `llvm/Demangle/Demangle.h`, libc `free`, and C++ string/byte headers.
- Integration role: probes crash-safety and memory-safety of the Microsoft demangler across arbitrary input.
- Risks: the input is copied into a `std::string` but not explicitly null-terminated beyond normal `c_str()` semantics; that is fine because `std::string::c_str()` guarantees termination. The comment header still mentions “Itanium Demangler”, which is stale and misleading.
- Study notes: the target intentionally ignores demangle output content; this is a pure robustness fuzzer, not a semantic oracle.

## `sources/llvm-project/llvm/tools/llvm-ml/CMakeLists.txt`
- Purpose: build script for the MASM-compatible `llvm-ml` tool and its option-table generation.
- Important symbols/config: links parser/disassembler/MC/Option/Support/TargetParser components; `tablegen(LLVM Opts.inc -gen-opt-parser-defs)` generates parser definitions from `Opts.td`; `add_llvm_tool_symlink(llvm-ml64 llvm-ml)` installs the 64-bit alias.
- Dependencies: target-wide asm parsers/disassemblers plus generated `Opts.inc`.
- Integration role: defines both the executable and its `ml64` frontend alias, which affects default bitness in `llvm-ml.cpp`.
- Risks: option-table generation is a hard build dependency via `MLTableGen`.
- Study notes: the `GENERATE_DRIVER` flag means this tool is wired into LLVM’s driver entrypoint mechanism rather than using a raw `main()`.

## `sources/llvm-project/llvm/tools/llvm-ml/Disassembler.cpp`
- Purpose: parses textual byte streams and disassembles them into emitted assembly/object streamer output, with optional “atomic block” grouping syntax using `[` and `]`.
- Important symbols: `PrintInsts()` repeatedly calls `MCDisassembler::getInstruction()` and emits decoded instructions or warnings; `SkipToToken()` strips whitespace/commas and `#` comments; `ByteArrayFromString()` parses numeric byte tokens into `ByteArrayTy`; `Disassembler::disassemble()` sets up MC objects and drives token/block parsing.
- Dependencies: `MCDisassembler`, `MCStreamer`, `MCContext`, `MCAsmInfo`, `MCRegisterInfo`, `TargetRegistry`, `MemoryBuffer`, and `SourceMgr`.
- Integration role: helper utility for `llvm-ml`, separate from the assembler path, likely supporting hex-input disassembly workflows.
- Risks: `SkipToToken()` uses `if (size_t Pos = Str.find_first_not_of(...))`, so `Pos == npos` is also truthy; `Str.substr(Pos)` with `npos` yields empty and the loop exits, but the condition style is subtle. `ByteArrayFromString()` always returns `false`; it signals errors only by mutating buffers and printing diagnostics, so callers rely on side effects more than the return value.
- Study notes: “atomic block” errors intentionally prevent resynchronization after an invalid instruction inside a block.

## `sources/llvm-project/llvm/tools/llvm-ml/Disassembler.h`
- Purpose: declares the `Disassembler` helper used by `llvm-ml`.
- Important symbols: single static `disassemble(...)` entrypoint taking target, triple, subtarget info, streamer, input buffer, source manager, and output stream.
- Dependencies: forward declarations only; minimal header surface.
- Integration role: isolates the textual-hex disassembly facility from the main tool driver.
- Risks: header guard name `LLVM_TOOLS_LLVM_MC_DISASSEMBLER_H` is broader/more generic than the file path and could collide conceptually with other disassembler headers if copied elsewhere.
- Study notes: the API is purely procedural and returns `int`, matching tool-driver style rather than `Expected`.

## `sources/llvm-project/llvm/tools/llvm-ml/Opts.td`
- Purpose: declarative option schema for `llvm-ml`, covering both LLVM-style flags and ML.EXE-compatible slash options.
- Important symbols/config: helper classes (`LLVMFlag`, `MLFlag`, `UnsupportedFlag`, etc.) define accepted prefixes; options cover target bitness, lex-only mode, output type, formatting/debug knobs, macro definitions, include paths, timestamp/UTC handling, and a large set of explicitly unsupported ML.EXE compatibility switches.
- Dependencies: TableGen `OptParser.td`; consumed by CMake-generated `Opts.inc`.
- Integration role: drives `llvm-ml.cpp` argument parsing and help generation, including aliasing (`/WX` -> `--fatal-warnings`, `/Zs` -> `--filetype null`, `/gmtime` -> `/utc`).
- Risks: many compatibility options parse successfully but are ignored with warnings; users may assume support that does not exist. Prefix rules deliberately reject `/` for LLVM-specific options to separate them from ML.EXE compatibility flags.
- Study notes: `bitness` uses `-m32`/`-m64`-style joined syntax under the name `"m"` rather than a full `--arch`-type spelling.

## `sources/llvm-project/llvm/tools/llvm-ml/llvm-ml.cpp`
- Purpose: driver for a MASM-compatible assembler frontend; handles option parsing, target setup, source/include configuration, assembly parsing, optional lex-only mode, and emission of assembly/object/null output.
- Important symbols/config: `MLOptTable` builds from generated `Opts.inc`; `GetTriple()` infers default bitness from executable name (`ml64` -> 64-bit); `AsLexInput()` configures MASM-specific lexer modes; `AssembleInput()` sets timestamps, builds `MCMasmParser`, target parser, lexer modes, and preprocessor-style macro definitions; `llvm_ml_main()` wires file discovery, unsupported-option warnings, `INCLUDE` env var handling, output streamer selection, and COFF `@feat.00` emission for SafeSEH.
- Dependencies: extensive MC stack (`MCAsmParser`, `MCTargetAsmParser`, `MCStreamer`, `MCObjectStreamer`, `MCInstPrinter`, `MCCodeEmitter`, `MCAsmBackend`), LLVM driver/option libraries, `Process::GetEnv`, and filesystem helpers.
- Integration role: front-end executable for MASM-like assembly, supporting object emission, pretty-printed assembly, null/syntax-only mode, and lex-only diagnostics.
- Risks: some time conversion paths use `gmtime` / `localtime`, explicitly noted as not thread-safe. Unsupported options only warn, which preserves compatibility syntax but may hide missing behavior. Input-file disambiguation treats non-file positional arguments as probable option typos.
- Study notes: unlike `llvm-mca`, this driver uses LLVM’s generated `*_main` pattern rather than a literal `main()`, and it sets `MCOptions.AssemblyLanguage = "masm"` plus MASM-specific lexer/parser flags throughout.

## `sources/llvm-project/llvm/tools/llvm-modextract/CMakeLists.txt`
- Purpose: build script for the `llvm-modextract` utility.
- Important symbols/config: links `BitReader`, `BitWriter`, `Core`, and `Support`; builds a single-tool executable from `llvm-modextract.cpp`.
- Dependencies: LLVM bitcode reader/writer libraries.
- Integration role: standalone utility in the tools tree.
- Risks: none beyond normal link-component drift.
- Study notes: small CMake footprint reflects the tool’s narrow scope.

## `sources/llvm-project/llvm/tools/llvm-modextract/llvm-modextract.cpp`
- Purpose: extracts one module from a multi-module bitcode file and writes it either as parsed/re-emitted bitcode or as a binary slice with copied string table.
- Important symbols/config: CLI flags `-b`, `-o`, positional input, and `-n`; `getBitcodeModuleList()` obtains module handles; `BinaryExtract` path copies raw module buffer into `BitcodeWriter` result and appends the module string table via `copyStrtab()`; non-binary path parses the selected module into an `LLVMContext` and calls `WriteBitcodeToFile`.
- Dependencies: bitcode reader/writer APIs, `MemoryBuffer`, `ToolOutputFile`, `ExitOnError`, and colorized diagnostics.
- Integration role: test/support utility for features using multi-module bitcode containers.
- Risks: module index bounds are checked, but binary extraction trusts the module buffer and strtab pairing as returned by `BitcodeModule`. Text says “binary extraction” though the output is still wrapped through `BitcodeWriter`, not a raw byte dump.
- Study notes: the binary path avoids parsing to IR, which is important when studying container-level behavior rather than semantic module contents.

## `sources/llvm-project/llvm/tools/llvm-mt/CMakeLists.txt`
- Purpose: conditionally builds the Windows manifest merge tool.
- Important symbols/config: hard-gated on `LLVM_ENABLE_LIBXML2`; links `Option`, `Support`, and `WindowsManifest`; generates `Opts.inc` from `Opts.td` via `MtTableGen`.
- Dependencies: libxml2-backed manifest support plus option-table generation.
- Integration role: skips the tool entirely when libxml2 is unavailable.
- Risks: absence of libxml2 silently removes the tool from the build except for a status message.
- Study notes: this file shows the external-library dependency boundary for manifest tooling.

## `sources/llvm-project/llvm/tools/llvm-mt/Opts.td`
- Purpose: declarative CLI for `llvm-mt`, mirroring many `mt.exe` spellings.
- Important symbols/config: supported options include `/manifest`, `/out:`, `/notify_update`, and help aliases; many others are grouped as `unsupported` and intentionally accepted only to warn/ignore.
- Dependencies: `llvm/Option/OptParser.td`; consumed by generated `Opts.inc`.
- Integration role: enables mt.exe-like slash-prefixed parsing with joined and separate forms.
- Risks: several “unsupported” options still appear in the parser and may create a false sense of compatibility; `canonicalize`, `check_for_duplicates`, and similar names are accepted but nonfunctional.
- Study notes: `manifest` is `Separate`, so multiple `/manifest file` pairs are expected rather than a comma list.

## `sources/llvm-project/llvm/tools/llvm-mt/llvm-mt.cpp`
- Purpose: platform-independent manifest merger roughly compatible with Microsoft `mt.exe`.
- Important symbols/config: generated `CvtResOptTable` parses options case-insensitively; invalid positional options are rejected with nearest-match suggestions; unsupported options emit warnings; manifests are merged through `windows_manifest::WindowsManifestMerger`; `/notify_update` compares merged output against existing output file and returns a special exit code if contents changed.
- Dependencies: LLVM option/driver support, `MemoryBuffer`, `FileOutputBuffer`, `WindowsManifestMerger`, and platform macros `LLVM_ON_UNIX` / `_WIN32`.
- Integration role: standalone tool that merges one or more manifest files and writes output in place or to `/out:`.
- Risks: `/notify_update` exit code is platform-specific and conditional, so callers must know both conventions. Output-file equality check uses raw byte comparison on buffers; formatting-only differences from the merger matter.
- Study notes: when only one input manifest is supplied and `/out:` is omitted, the tool edits the same path in place by design.

## `sources/llvm-project/llvm/tools/llvm-nm/CMakeLists.txt`
- Purpose: build script for `llvm-nm` and optional `nm` symlink.
- Important symbols/config: links a wide object/symbolization/demangling stack, generates `Opts.inc` from `Opts.td`, and adds the host-tool setup via `setup_host_tool`; installs `nm -> llvm-nm` symlink when `LLVM_INSTALL_BINUTILS_SYMLINKS` is enabled.
- Dependencies: object-format, demangling, textapi, symbolization, target info/parsers, and generated option table.
- Integration role: standard LLVM command-line tool packaging for symbol-table inspection.
- Risks: broad link surface suggests feature-rich behavior; any option/schema changes in `Opts.td` require regenerated tables.
- Study notes: `intrinsics_gen` appears as an explicit dependency, so this tool consumes LLVM IR/bitcode-related symbol paths in addition to native object formats.

## `sources/llvm-project/llvm/tools/llvm-nm/Opts.td`
- Purpose: declarative option schema for `llvm-nm`, including generic GNU-like flags plus Mach-O/XCOFF-specific extensions and many aliases.
- Important symbols/config: helper multiclasses `BB` and `Eq` generate paired `--foo` / `--no-foo` and `--name=` / `--name value` forms; core options cover demangling, format, sorting, filtering, radices, line numbers, dynamic/debug/special symbols, and filename/size printing; Mach-O group adds dyldinfo, arch, section, and hex-dump options; XCOFF group adds `--no-rsrc`.
- Dependencies: `llvm/Option/OptParser.td`.
- Integration role: feeds generated parser tables for the `llvm-nm` driver.
- Risks: many aliases overlap traditional Unix nm spellings; precedence and interaction are determined later in the driver, not here. `without_aliases` is hidden, so it is part of the API surface but not normal help output.
- Study notes: this file is the quickest way to see which object-format-specific behaviors `llvm-nm` exposes at the CLI boundary, even without the implementation source.
