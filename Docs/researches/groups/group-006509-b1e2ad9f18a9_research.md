## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonHardwareLoops.cpp`
- Purpose: `MachineFunctionPass` that recognizes countable Hexagon machine loops and rewrites them to `loop0/loop1` + `endloop` hardware-loop form, including preheader creation and latch cleanup.
- Important symbols/config: hidden flags `hexagon-hwloop-preheader`, `hwloop-spec-preheader`, and debug-only `hexagon-max-hwloop` / `hexagon-hwloop-phfn`; statistic `NumHWLoops`; core helpers are `findInductionRegister`, `getLoopTripCount`, `computeCount`, `fixupInductionVariable`, and `createPreheaderForLoop`.
- Core logic: scans PHIs in the header for `R.next = R + imm`, analyzes loop-exit compare/branch via `HexagonInstrInfo`, derives a `CountValue` trip count, emits `J2_loop{i,r}` in the preheader, replaces the exit branch with `ENDLOOP{0,1}`, then removes dead compare/bump instructions.
- Dependencies: tightly coupled to `MachineLoopInfo`, `MachineDominatorTree`, `MachineRegisterInfo`, `HexagonInstrInfo`, `HexagonRegisterInfo`, and Hexagon compare/branch analysis APIs (`analyzeBranch`, `analyzeCompare`, `getPredReg`, `isValidOffset`, `isExtendable`).
- Integration role: late machine-level target optimization after loop normalization/strength reduction; it assumes machine CFG structure is analyzable and may synthesize missing preheaders so later passes (including SWP per comments) can work.
- Risks: transformation is highly pattern- and heuristic-driven; underflow/wrap analysis is intentionally crude, compare fixing rewrites immediates/register uses in place, and CFG/PHI/dominator updates in `createPreheaderForLoop` are delicate. Visible code also maps `C2_cmpgeui` to `GEs`, which looks suspicious for an unsigned compare and is worth verifying.
- Study notes: focus first on `convertToHardwareLoop` as the orchestration path, then trace `fixupInductionVariable` and `computeCount`; `CountValue` is just a lightweight reg/immediate wrapper for trip-count materialization.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonHazardRecognizer.cpp`
- Purpose: post-RA scheduler hazard recognizer for Hexagon packetization, using DFA resource tracking plus a few target-specific scheduling preferences.
- Important symbols/config: packet state lives in `PacketNum`, `UsesDotCur`, `DotCurPNum`, `UsesLoad`, `PrefVectorStoreNew`, and `RegDefs`; main overrides are `Reset`, `getHazardType`, `AdvanceCycle`, `EmitInstruction`, `ShouldPreferAnother`.
- Core logic: `getHazardType` first consults `DFAPacketizer::canReserveResources`; if a store may become `.new`, it synthesizes the `.new` opcode and rechecks resources. `EmitInstruction` tracks defs in the current packet, reserves resources, and records preferences for `.cur` consumers, avoiding multiple loads, and vector stores likely to become `.new`.
- Dependencies: depends on `HexagonInstrInfo` hooks such as `isZeroCost`, `mayBeNewStore`, `getDotNewOp`, `mayBeCurLoad`, `isHVXVec`; consumes `SUnit` successor latency/reg-dependence information from `ScheduleDAG`.
- Integration role: steers post-register-allocation instruction scheduling/packet formation so machine packets obey Hexagon resource rules while biasing toward profitable packet shapes.
- Risks: heuristics are local to one packet and intentionally approximate; `.new` viability depends on current `RegDefs`, so scheduling order matters. Temporary `MachineInstr` construction for probing resources is correct but easy to overlook when debugging performance or allocator behavior.
- Study notes: read `ShouldPreferAnother` together with `EmitInstruction`; most of the recognizer’s “profitability” behavior is encoded as packet-local state, not as hard hazards.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonHazardRecognizer.h`
- Purpose: declaration of the Hexagon post-RA hazard recognizer and its packet-local bookkeeping.
- Important symbols/config: owns `DFAPacketizer *Resources`, `const HexagonInstrInfo *TII`, per-packet preference state (`UsesDotCur`, `UsesLoad`, `PrefVectorStoreNew`) and `SmallSet<unsigned, 8> RegDefs`; exposes the standard `ScheduleHazardRecognizer` callbacks.
- Dependencies: includes `HexagonInstrInfo.h`, `HexagonSubtarget.h`, `DFAPacketizer.h`, and `ScheduleHazardRecognizer.h`; constructor obtains the DFA packetizer from `HexagonSubtarget::createDFAPacketizer`.
- Integration role: interface layer used by the scheduler; the implementation file supplies all behavior, while this header defines the target-specific state contract.
- Risks: include guard name uses `HEXAGONPROFITRECOGNIZER` instead of `HEXAGONHAZARDRECOGNIZER`; harmless if unique, but it is a maintenance smell. `RegDefs` stores `unsigned` rather than `Register`, reflecting older APIs and worth watching during refactors.
- Study notes: comments explain the intended preferences well, especially `.cur` and `.new` store handling; use this header as a map before reading the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonIICHVX.td`
- Purpose: TableGen itinerary definitions for HVX instruction classes used by scheduling/resource modeling.
- Important symbols/config: defines itinerary classes `CVI_GATHER_PSEUDO` and `CVI_VA`; `HVXItin` wraps `HVXItin_list` containing `InstrItinData` entries with stage/resource usage and forwarding latencies.
- Core logic: `CVI_VA` consumes one scalar slot plus one HVX execution resource cluster and advertises `[9,7,7,7]` latencies with `HVX_FWD` forwarding. `CVI_GATHER_PSEUDO` intentionally models gather pseudos with four stages, using `SLOT0`, `SLOT1`, `CVI_ST`, and `CVI_MPY01/CVI_XLSHF`.
- Dependencies: relies on resource names and itinerary classes defined elsewhere in Hexagon schedule descriptions; emitted data feeds the DFA packetizer / scheduler tables.
- Integration role: scheduling metadata, not executable code; it shapes packet/resource legality for HVX ops and gather pseudos after instruction selection.
- Risks: comment notes a deliberate modeling compromise: `CVI_LD` is omitted to avoid exceeding `MaxResTerms`. That keeps tables simpler but means gather pseudos are only approximately modeled.
- Study notes: this file is small but important for understanding why scheduler behavior may not line up perfectly with real gather load pressure.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonIICScalar.td`
- Purpose: scalar and pseudo instruction itinerary definitions for Hexagon, extracted from V62 scheduling classes.
- Important symbols/config: `PseudoItin_list` covers `PSEUDO`, `PSEUDOM`, `DUPLEX`, `tc_ENDLOOP`; `ScalarItin_list` covers `LD_tc_ld_SLOT01` and `ST_tc_st_SLOT01` with explicit slot occupancy, latencies, and `Hex_FWD` forwarding.
- Dependencies: depends on itinerary class names/resource tokens defined in the broader Hexagon schedule model; consumed by generated scheduler/packetizer tables.
- Integration role: baseline scalar scheduling metadata, including explicit modeling of `ENDLOOP` as `SLOT_ENDLOOP`, which matters for hardware-loop packet legality.
- Risks: comments say these are hand-extracted and intended to be auto-generated later, so drift from the authoritative schedule source is a real maintenance risk.
- Study notes: useful companion to `HexagonHardwareLoops.cpp`; `tc_ENDLOOP` shows where hardware-loop terminators enter the scheduling model.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonISelDAGToDAG.cpp`
- Purpose: Hexagon SelectionDAG-to-machine-instruction selector plus substantial DAG preprocessing and target-specific lowering glue.
- Important symbols/config: hidden flags `isel-rebalance-addr`, `rebalance-only-opt`, `rebalance-only-imbal`, `hexagon-isel-su`; pass name/debug type; many custom selectors including `SelectIndexedLoad/Store`, intrinsic selectors, vector/predicate conversions, `SelectFDiv`, and address-tree rebalancing.
- Core logic: selects Hexagon opcodes for indexed memory ops, circular/bit-reverse/new circular intrinsics, special shifts/multiply-immediate folds, frame-index handling, carry ops, vector alignment, boolean/FP constants, and software sequences for `FDIV`. `PreprocessISelDAG` rewrites DAG patterns to better match Hexagon addressing and predicate idioms, then optionally rebalances address trees with a Huffman-like reconstruction algorithm.
- Dependencies: heavily tied to `HexagonInstrInfo`, `HexagonSubtarget`, `HexagonMachineFunctionInfo`, `HexagonISelLowering`, intrinsic IDs, `SelectionDAG` mutation APIs, and generated matcher code from `HexagonGenDAGISel.inc`.
- Integration role: central target instruction-selection pass from legalized DAG to Hexagon machine nodes; also emits entry `PS_aligna` and later updates its immediate when stack alignment requirements grow.
- Risks: many transformations mutate the DAG aggressively and depend on exact node shapes, one-use assumptions, target memory alignment, and opcode-specific semantics. Address rebalancing is powerful but subtle: it tracks synthetic weights/heights, RAUW state, and target-specific profitability rules, so regressions can be non-obvious.
- Study notes: read in layers: `Select` dispatch, then memory/intrinsic selectors, then preprocessing (`pp*` helpers), then `rebalanceAddressTrees`. The file mixes legality, profitability, and peephole-style canonicalization, so keeping those roles separate helps comprehension.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonISelDAGToDAG.h`
- Purpose: declaration of `HexagonDAGToDAGISel` and its legacy pass wrapper.
- Important symbols/config: caches `HST`, `HII`, `HRI` per function; overrides `runOnMachineFunction`, `ComplexPatternFuncMutatesDAG`, `PreprocessISelDAG`, `emitFunctionEntryCode`, `Select`, and inline-asm memory selection; declares all custom selectors and preprocessing helpers, plus address-rebalancing state maps `RootWeights`, `RootHeights`, `GAUsesInFunction`.
- Dependencies: extends `SelectionDAGISel`, includes target machine/subtarget headers, and pulls in generated selector declarations via `HexagonGenDAGISel.inc`.
- Integration role: public contract for the large selector implementation; `runOnMachineFunction` refreshes subtarget pointers each invocation and always returns `true` after `SelectionDAGISel::runOnMachineFunction`, followed by `updateAligna()`.
- Risks: the class exposes many narrowly specialized helpers, so behavior is distributed and easy to couple accidentally. `ComplexPatternFuncMutatesDAG()` returning `true` is important: callers/pattern authors must assume complex pattern matching may rewrite the DAG mid-selection.
- Study notes: use the header as an index. The presence of HVX-specific helpers, intrinsic selectors, and address-tree machinery signals that this selector is not just pattern-generated; substantial target logic lives in handwritten C++.
