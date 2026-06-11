## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/MatchContext.h`
- Purpose: defines two matcher contexts that let generic SelectionDAG combine/match code work either on ordinary nodes (`EmptyMatchContext`) or VP nodes (`VPMatchContext`).
- Important symbols: `getRootBaseOpcode`, `match`, `getNode`, `isOperationLegal`, `isOperationLegalOrCustom`, `getNumOperands`. `VPMatchContext` additionally captures `RootMaskOp` and `RootVectorLenOp` from the root VP node.
- VP behavior: `match` treats VP opcodes as compatible with their base opcode only if base opcode matches, mask is either identical to the root mask or all-ones, and explicit vector length matches the root EVL. `getNode` re-materializes VP nodes by mapping base opcodes back through `ISD::getVPForBaseOpcode(...)`.
- Dependencies/integration: depends on `SelectionDAG`, `TargetLowering`, and VP helpers in `ISD`. This is an adapter layer for code that wants one matching API across scalar/non-VP and VP forms.
- Risks: heavy reliance on `assert` for VP/base-opcode and operand-position invariants; unsupported VP forms with different mask/EVL layouts will fail hard in debug builds. The TODO notes incomplete support for emitting VP intrinsics when mask/vector-length are null or nonstandard.
- Study notes: the key idea is “same combine logic, context-specific legality/matching/building.” Track how `getNumOperands` hides the trailing VP mask/EVL pair from callers.

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/ResourcePriorityQueue.cpp`
- Purpose: implements a DFA/resource-aware scheduling priority queue for VLIW-oriented pre-RA scheduling. It biases instruction order to fit packet resources while still considering latency and register pressure.
- Important symbols/configuration: hidden flags `disable-dfa-sched` and `dfa-sched-reg-pressure-threshold`; core methods `initNodes`, `push`, `pop`, `isResourceAvailable`, `reserveResources`, `regPressureDelta`, `SUSchedulingCost`, `scheduledNode`.
- Dependencies: uses `CreateTargetScheduleState` from `TargetInstrInfo`, itinerary data, `TargetRegisterInfo`, `TargetLowering`, and `SUnit` DAG edges. Packet/resource tracking goes through `ResourcesModel`.
- Integration role: this is the queue implementation used by the VLIW top-down scheduler; it does not emit bundles, but it shapes the schedule so final instruction order better fits packetization constraints.
- Risks: register-pressure modeling is heuristic and local, based on counting predecessor/successor value flows rather than exact liveness. Packet legality ignores some pseudos/special opcodes, and `pop()` recomputes costs linearly over the queue. Physical-register interactions are handled only indirectly.
- Study notes: focus on the split between resource feasibility (`isResourceAvailable`/`reserveResources`) and ranking (`SUSchedulingCost`). Also note how `scheduledNode(nullptr)` is used by callers as a packet/reset marker.

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SDNodeDbgValue.h`
- Purpose: carries debug-location/value metadata through SDISel before final `DBG_VALUE` / label emission.
- Important symbols: `SDDbgOperand` union-like value carrier with kinds `SDNODE`, `CONST`, `FRAMEIX`, `VREG`; `SDDbgValue` storing location operands, extra SDNode dependencies, `DIVariable`, `DIExpression`, `DebugLoc`, order, indirect/variadic flags, invalidated/emitted state; `SDDbgLabel` for dbg labels.
- Dependencies: forward-declared debug IR nodes, `Register`, `DebugLoc`, `BumpPtrAllocator`, `ArrayRef`/`SmallVector` idioms.
- Integration role: `ScheduleDAGSDNodes::EmitSchedule` consults these objects when mapping scheduled SDNode results to machine debug instructions. `Order` is the source-order anchor for later placement.
- Risks: lifetime is allocator-based and intentionally non-owning; copy ctor, assignment, and destructor are deleted because arrays are bump-allocated and never individually freed. Consumers must respect `isInvalidated`/`isEmitted` to avoid stale or duplicate debug emission.
- Study notes: `getSDNodes()` defines the dependency model for a debug value: all `SDNODE` location ops plus `AdditionalDependencies`. Variadic locations are allowed only when not indirect.

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SDNodeInfo.cpp`
- Purpose: verifies that a concrete `SDNode` matches its table-driven descriptor: result count/types, operand count/types, glue/chain placement, variadic operand rules, and selected type constraints.
- Important symbols: `reportNodeError`, `checkResultType`, `checkOperandType`, helper `SDNodeValue`, and `SDNodeInfo::verifyNode`.
- Dependencies: `SDNodeDesc`/`SDTypeConstraint` metadata, `SelectionDAG`, `TargetLowering`, subtarget hardware-mode lookup, and `report_fatal_error`.
- Integration role: defensive validator for generated or transformed DAG nodes. It gives richer diagnostics than raw asserts by printing the failing node and specific mismatch.
- Risks: only some constraint kinds are actively checked here (`SDTCisVT`, `SDTCVecEltisVT`, structural checks). Many other constraint kinds currently fall through, so verification is not exhaustive. Failures are fatal.
- Study notes: the file is mostly about mapping from descriptor-space indexing to actual node operands/results, especially with chain/glue occupying implicit slots. The `iPTR` case is lowered through `TargetLowering::getPointerTy`.

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/ScheduleDAGFast.cpp`
- Purpose: implements a minimal bottom-up pre-RA scheduler and a “linearize only” alternative. The fast scheduler prioritizes compile speed over scheduling quality.
- Important symbols/configuration: `FastPriorityQueue`, `ScheduleDAGFast`, stats `NumUnfolds/NumDups/NumPRCopies`, live-physical-register tracking arrays, and the bottom-up loop `ListScheduleBottomUp`. Also defines `ScheduleDAGLinearize`.
- Dependencies: built on `ScheduleDAGSDNodes`, `InstrEmitter`, `TargetInstrInfo`, `TargetRegisterInfo`, inline asm parsing, and `SUnit` graph machinery.
- Integration role: registered as schedulers `"fast"` and `"linearize"`. `ScheduleDAGFast` resolves live physreg conflicts by delaying, backtracking through duplication/unfolding, or inserting copies. `ScheduleDAGLinearize` simply topologically emits the DAG and is explicitly unsafe for physreg-heavy targets.
- Risks: heuristics are intentionally weak; bottom-up physreg handling only addresses a narrow class of conflicts and assumes single interfering reg in some repair paths. Linearization ignores true scheduling concerns and warns about physreg dependency issues.
- Study notes: compare `CopyAndMoveSuccessors` here against the richer RRList version; this file uses similar repair techniques with far less bookkeeping. `forceUnitLatencies()` returning true explains why height/depth precision is coarse.

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/ScheduleDAGRRList.cpp`
- Purpose: implements LLVM’s heavier bottom-up register-pressure-reduction schedulers, including `"list-burr"`, `"source"`, `"list-hybrid"`, and `"list-ilp"`.
- Important symbols/configuration: many hidden tuning flags (`disable-sched-cycles`, `disable-sched-reg-pressure`, `disable-sched-live-uses`, `disable-sched-vrcycle`, `disable-sched-physreg-join`, `disable-sched-stalls`, `disable-sched-critical-path`, `disable-sched-height`, `disable-2addr-hack`, `max-sched-reorder`, `sched-avg-ipc`). Core classes are `ScheduleDAGRRList`, `RegReductionPQBase`, and `RegReductionPriorityQueue<SF>` with sorter policies.
- Dependencies: `ScheduleDAGSDNodes`, `ScheduleHazardRecognizer`, `TargetLowering`, `TargetInstrInfo`, `TargetRegisterInfo`, topological sorting, inline asm, reg masks, and machine register classes/costs.
- Integration role: this is the main pre-RA bottom-up scheduler family. It combines latency, hazard, liveness, physreg interference, pseudo-edge insertion, backtracking, duplication, unfolding, and copy insertion into one framework.
- Risks: complexity is high and stateful. It mutates DAG edges during scheduling, relies on approximate register-pressure accounting (`NumRegDefsLeft`, representative RC costs), and has many heuristic escape hatches. Call-sequence handling uses a synthetic “CallResource” register slot, which is subtle but critical.
- Study notes: good anchors are `PickNodeToScheduleBottomUp`, `DelayForLiveRegsBottomUp`, `BacktrackBottomUp`, `PrescheduleNodesWithMultipleUses`, and `AddPseudoTwoAddrDeps`. The file is best read as three layers: scheduler loop, physreg/conflict repair, then priority-queue heuristics.

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/ScheduleDAGSDNodes.cpp`
- Purpose: shared infrastructure for SDNode-based schedulers: builds the `SUnit` graph, computes dependencies/latencies, clusters loads, manages clones, and emits scheduled machine instructions plus debug info.
- Important symbols/configuration: `HighLatencyCycles` option; `newSUnit`, `Clone`, `BuildSchedGraph`, `BuildSchedUnits`, `AddSchedEdges`, `ClusterNeighboringLoads`, `computeLatency`, `computeOperandLatency`, `EmitSchedule`, `RegDefIter`.
- Dependencies: `SelectionDAG`, `InstrEmitter`, `TargetInstrInfo`, `TargetLowering`, `TargetRegisterInfo`, itineraries, debug-value support from `SDNodeDbgValue.h`, and machine-function metadata helpers.
- Integration role: all schedulers in this subset inherit from this class. It normalizes SelectionDAG into schedulable units, including glue grouping and passive-node filtering, then later lowers the scheduled sequence into `MachineInstr`s.
- Risks: graph construction overloads `SDNode::NodeId` as an `SUnit` index, so cloning and late mutation must keep that invariant consistent. Load clustering mutates nodes by adding/removing glue and depends on target hooks like `areLoadsFromSameBasePtr` and `shouldScheduleLoadsNear`.
- Study notes: the two most important phases are `BuildSchedUnits` and `AddSchedEdges`. `EmitSchedule` is also worth studying because it explains how schedule-time clones, physreg copies, debug values, call-site info, and metadata survive into MIR.

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/ScheduleDAGSDNodes.h`
- Purpose: declares the common SDNode scheduling DAG abstraction used by all concrete SelectionDAG schedulers in this directory.
- Important symbols: `ScheduleDAGSDNodes` fields `BB`, `DAG`, `InstrItins`, `Sequence`; API points `Run`, `newSUnit`, `Clone`, `BuildSchedGraph`, `InitNumRegDefsLeft`, `computeLatency`, `computeOperandLatency`, `Schedule`, `EmitSchedule`, `VerifyScheduledSequence`, and nested `RegDefIter`.
- Dependencies: inherits from `ScheduleDAG`; includes SelectionDAG node types, machine basic blocks, SUnit infrastructure, and machine value types.
- Integration role: this header defines the contract concrete schedulers implement. It also documents key model assumptions: passive nodes are not scheduled, glued SDNodes are merged into one `SUnit`, and SDNode scheduling DAGs do not use anti/output deps.
- Risks: comments explicitly note that physical-register dependence information is not represented in the DAG and must be handled by schedulers themselves; that omission drives much of the extra complexity in the `.cpp` schedulers.
- Study notes: read this first to understand what the concrete schedulers are allowed to assume. `isPassiveNode` is especially important because it controls which SelectionDAG nodes never become `SUnit`s.

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/ScheduleDAGVLIW.cpp`
- Purpose: implements a top-down SelectionDAG scheduler for VLIW targets, using a priority queue plus a hazard recognizer.
- Important symbols: `ScheduleDAGVLIW`, `PendingQueue`, `HazardRec`, `releaseSucc`, `releaseSuccessors`, `scheduleNodeTopDown`, `listScheduleTopDown`, stats `NumNoops` and `NumStalls`, and scheduler registration `"vliw-td"`.
- Dependencies: `ScheduleDAGSDNodes`, `ResourcePriorityQueue`, `ScheduleHazardRecognizer`, `TargetInstrInfo`, and `TargetSubtargetInfo`.
- Integration role: orchestrates the top-down schedule while delegating ranking to `ResourcePriorityQueue` and hazard decisions to the target hazard recognizer. It emits explicit noops when hazards require them.
- Risks: asserts that assigned physreg deps are unsupported in this scheduler, so it is only valid for targets/workloads where the DAG plus hazard model are sufficient. Pending nodes become available strictly by depth/cycle, which assumes latency info is trustworthy.
- Study notes: contrast this with the bottom-up schedulers. This file is much smaller because most VLIW-specific sophistication lives in `ResourcePriorityQueue` and target hazard/resource models.
