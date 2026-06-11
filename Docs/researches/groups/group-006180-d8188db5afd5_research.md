## `sources/llvm-project/llvm/include/llvm/CodeGen/SelectionDAGNodes.h`
- Purpose: core type system for SelectionDAG IR. Defines `SDValue`, `SDUse`, `SDNode`, many concrete node subclasses, constant/vector helpers, memory-node families, and graph/printing utilities used from DAG construction through instruction selection and lowering.
- Important symbols: `SDVTList` interns result-type lists; `SDValue` is `(SDNode*, result-index)` and forwards most node queries; `SDUse` maintains def-use lists; `SDNodeFlags` carries IR-derived nowrap/fast-math/inbounds/etc. flags into backend DAG nodes.
- `SDNode` packs opcode, result types, operands, use-list, debug location, IDs, and subclass bitfields into a compact base. The bitfield union is layout-sensitive and shared across many subclasses (`LoadSDNodeBits`, `StoreSDNodeBits`, etc.), so widening fields or changing packing is ABI-sensitive inside LLVM.
- Memory/integration role: `MemSDNode` and descendants encode `MachineMemOperand` metadata, atomics, alignments, AA/range metadata, volatility, VP/masked/gather/scatter forms, and are the bridge from legalized DAG memory ops to MachineInstr selection.
- Other notable node families: constants (`ConstantSDNode`, `ConstantFPSDNode`), address-like nodes (`GlobalAddressSDNode`, `FrameIndexSDNode`, `BlockAddressSDNode`, `ExternalSymbolSDNode`), vector nodes (`ShuffleVectorSDNode`, `BuildVectorSDNode`), and machine/selection artifacts (`MachineSDNode`, `HandleSDNode`, `PseudoProbeSDNode`).
- Risks: many APIs assume exact operand numbering by opcode; helper methods like `getBasePtr()`/`getMask()` are brittle if opcode forms change. `HandleSDNode` and `MachineSDNode` deliberately bypass normal ownership/lifetime patterns. DenseMap sentinels reserve `ResNo == -1/-2`, so `SDValue` result numbers are constrained.
- Study notes: start from `SDNode`/`SDValue`/`MemSDNode`, then read the node-class hierarchies by opcode family. The `ISD::*` helpers near the end show which node predicates/normal forms downstream combines expect.

## `sources/llvm-project/llvm/include/llvm/CodeGen/SelectionDAGTargetInfo.h`
- Purpose: target customization interface for SelectionDAG lowering and instruction selection.
- Important symbols: `SelectionDAGTargetInfo` exposes hooks for target opcode naming/validation and target-specific lowering of libcalls/intrinsics like `memcpy`, `memmove`, `memset`, `memcmp`, `strcpy`, `strlen`, `memchr`, `strstr`, and `settag`.
- Dependencies: tightly coupled to `SelectionDAG`, `SDValue`, `MachineMemOperand` semantics, and generated node descriptions via `SDNodeInfo`.
- Integration role: the legalizer/lowering pipeline can ask the target for inline/custom DAG sequences; returning null `SDValue` or null pairs means “fall back to generic lowering/libcall”.
- `SelectionDAGGenTargetInfo` is the TableGen-backed adapter. It resolves target node names, memory-opcode classification (`SDNPMemOperand`), strict-FP flags (`SDNFIsStrictFP`), and structural verification from generated node descriptors.
- Risks: `isTargetMemoryOpcode()` must match node creation discipline because such nodes must be built with memrefs. Misreporting strict FP or FP exceptions can silently break constrained FP semantics.

## `sources/llvm-project/llvm/include/llvm/CodeGen/ShadowStackGCLowering.h`
- Purpose: declares the new-pass-manager module pass that lowers ShadowStack GC support.
- Important symbol: `ShadowStackGCLoweringPass::run(Module &, ModuleAnalysisManager &)`.
- Dependencies: only `llvm/IR/PassManager.h` is visible here; implementation details are intentionally hidden.
- Integration role: this is a required module-level transformation pass, likely inserted in GC-related codegen preparation before lower backend stages consume the rewritten IR.
- Risks/study note: header gives no policy/details; any behavior analysis requires the `.cpp`.

## `sources/llvm-project/llvm/include/llvm/CodeGen/ShrinkWrap.h`
- Purpose: declares the machine-function pass for shrink wrapping, i.e. moving prologue/epilogue work into colder/necessary regions.
- Important symbols: `ShrinkWrapPass::run` and `getRequiredProperties()`, which requires `NoVRegs`.
- Integration role: this is a post-RA style pass operating on physical-register machine code, coordinated with target frame lowering hooks like `enableShrinkWrapping`, `canUseAsPrologue`, and `canUseAsEpilogue`.
- Risk: property gate is important; running before virtual registers are eliminated would violate assumptions.
- Study note: pair this with `TargetFrameLowering` to see target opt-in and constraints.

## `sources/llvm-project/llvm/include/llvm/CodeGen/SjLjEHPrepare.h`
- Purpose: declares the IR function pass that prepares setjmp/longjmp exception handling.
- Important symbols: `SjLjEHPreparePass`, constructor-captured `const TargetMachine *TM`, and `run(Function &, FunctionAnalysisManager &)`.
- Dependencies: IR pass manager plus `TargetMachine` forward declaration.
- Integration role: target-aware EH lowering step before backend-specific codegen; target machine presence implies behavior may vary by ABI/platform.
- Risk: because it is a required pass carrying target state, pipeline ordering matters relative to other EH and lowering passes.

## `sources/llvm-project/llvm/include/llvm/CodeGen/SlotIndexes.h`
- Purpose: defines `SlotIndex` and `SlotIndexes`, the instruction-position numbering system used heavily by live interval analysis and register allocation.
- Important symbols: `SlotIndex` wraps an `IndexListEntry*` plus 2-bit slot (`Block`, `EarlyClobber`, `Register`, `Dead`). Distances are encoded in units of `Slot_Count`, with `InstrDist = 16`.
- `SlotIndexes` owns the index list, machine-instr-to-index map, MBB start/end ranges, and block lookup tables. It supports analysis construction, repair after CFG/MI edits, local/global renumbering, and both new/legacy pass-manager wrappers.
- Integration role: central dependency for `LiveIntervals`, liveness, bundle-aware instruction indexing, spill placement, and passes that mutate machine instructions while preserving register-allocation invariants.
- Risks: debug instructions are deliberately not indexed; bundled instructions share the bundle-start index; invalidating indexes without `repairIndexesInRange`, `insertMachineInstrInMaps`, `remove*FromMaps`, or `packIndexes` can corrupt later RA analyses.
- Binary-tool relevance: slot semantics distinguish early-clobber, normal def/use, and dead-def kill points, which directly affect interference and spill code decisions.
- Study note: understand `getInstructionIndex`, `getMBBStartIdx/EndIdx`, and the insert/remove/replace APIs first; those are the contracts most mutation passes rely on.

## `sources/llvm-project/llvm/include/llvm/CodeGen/SpillPlacement.h`
- Purpose: analysis/solver for optimal spill code placement across CFG edge bundles, used by the register allocator.
- Important symbols: `SpillPlacement`, `BorderConstraint`, `BlockConstraint`, workflow methods `prepare`, `addConstraints`, `addPrefSpill`, `addLinks`, `scanActiveBundles`, `iterate`, `finish`.
- Dependencies: `EdgeBundles`, `MachineBlockFrequencyInfo`, block frequencies, sparse sets, and a per-function precomputed node network.
- Integration role: given live-range constraints, computes which edge bundles should keep a value in a register versus spilled to stack, minimizing weighted violations by profile frequency.
- Risks: API is stateful across phases; callers must follow the prepare/add/scan/iterate/finish sequence. Results are bundle-level, not intra-block placement, so misuse can over-assume precision.
- Study note: the header reveals this is a thresholded iterative network solver, not a simple greedy heuristic.

## `sources/llvm-project/llvm/include/llvm/CodeGen/Spiller.h`
- Purpose: abstract interface for spilling/rematerialization engines used by register allocation.
- Important symbols: pure-virtual `spill(LiveRangeEdit&, AllocationOrder*)`, `getSpilledRegs()`, `getReplacedRegs()`, optional `postOptimization()`, and factory `createInlineSpiller(...)`.
- Dependencies: live interval infrastructure (`LiveIntervals`, `LiveStacks`, `LiveRegMatrix`, `LiveRangeEdit`), dominance, block frequency, and `VirtRegMap`.
- Integration role: isolates spill policy/implementation from the allocator. The provided factory creates an inline spiller that inserts code immediately rather than deferring via `VirtRegMap`.
- Risks: implementations must preserve all liveness/stack invariants across several analyses simultaneously. `RequiredAnalyses` makes those dependencies explicit.

## `sources/llvm-project/llvm/include/llvm/CodeGen/StackColoring.h`
- Purpose: declares the machine-function pass for stack coloring.
- Important symbol: `StackColoringPass::run`.
- Integration role: post-IR, machine-level stack slot reuse optimization; typically reduces frame size by overlapping lifetimes of stack objects.
- Dependencies: only machine pass manager is exposed here.
- Study note: behavior is opaque in the header; useful mainly as a pipeline entry point.

## `sources/llvm-project/llvm/include/llvm/CodeGen/StackFrameLayoutAnalysisPass.h`
- Purpose: declares a machine-function analysis pass for stack frame layout.
- Important symbol: `StackFrameLayoutAnalysisPass::run`.
- Integration role: analysis-only hook for inspecting/reporting final or intermediate stack layout in machine code pipelines.
- Dependencies: only machine pass manager here.
- Risk/study note: no result type or API is exposed in this header, so the useful consumer-facing surface must be in implementation or related analysis registration code.

## `sources/llvm-project/llvm/include/llvm/CodeGen/StackMaps.h`
- Purpose: stack map and patchpoint/statepoint metadata encoding for runtime services such as GC, deoptimization, and patchable calls.
- Important symbols: operand decoders `StackMapOpers`, `PatchPointOpers`, `StatepointOpers`; serializer/collector `StackMaps`; serialized record pieces `Location`, `LiveOutReg`, `FunctionInfo`, `CallsiteInfo`.
- Dependencies: `MachineInstr`, `AsmPrinter`, MC layer (`MCSymbol`, `MCExpr`, `MCStreamer`), calling conventions, target register info, and debug/printing infrastructure.
- Integration role: records MI-level stackmap/patchpoint/statepoint operands, normalizes them into location/live-out entries, interns constants, then emits the dedicated stack map section for runtime consumers.
- ABI/binary relevance: operand ordering is rigid and explicitly documented in comments. `LocationType`, register numbers, constant-pool indices, live-out encoding, and callsite offsets are part of the emitted binary contract.
- Risks: statepoint parsing is especially positional and mixed-format; `STACKMAP`, `PATCHPOINT`, and `STATEPOINT` use slightly different label-placement and operand conventions. Any target or MI form change must keep these parsers synchronized.
- Study note: read the operand-wrapper classes first; they encode the de facto MI schema that all producers/consumers rely on.

## `sources/llvm-project/llvm/include/llvm/CodeGen/StackProtector.h`
- Purpose: stack protector analysis and transformation interfaces across new and legacy pass managers.
- Important symbols: `SSPLayoutInfo` stores per-`AllocaInst` `MachineFrameInfo::SSPLayoutKind`, buffer-size threshold, and booleans for required protection/prologue/IR-check emission. `SSPLayoutAnalysis` computes this. `StackProtectorPass` is the new PM pass, and `StackProtector` is the legacy `FunctionPass`.
- Dependencies: IR CFG/instructions, `MachineFrameInfo`, target machine/lowering, pass manager, dominator-tree updating, and target triple support.
- Integration role: decides whether a function needs protection, how protected allocas should be laid out, whether checks are emitted in IR or deferred to SelectionDAG, and copies layout info into `MachineFrameInfo` for later backend stages.
- Risks: split responsibility between IR emission and SelectionDAG emission (`shouldEmitSDCheck`) makes pipeline ordering and target policy significant. Wrong layout classification can undermine stack-canary coverage or placement.
- Study note: `requiresStackProtector` is the main high-level policy hook; `SSPLayoutInfo` is the data handoff object to later codegen.

## `sources/llvm-project/llvm/include/llvm/CodeGen/StackSlotColoring.h`
- Purpose: declares the machine-function pass for stack slot coloring.
- Important symbol: `StackSlotColoringPass::run`; pass is `OptionalPassInfoMixin`.
- Integration role: machine-level optimization for merging/reusing spill or stack slots after liveness analysis.
- Study note: distinct from `StackColoring`; naming suggests focus on slot reuse in backend stack frame objects rather than source-level allocas.

## `sources/llvm-project/llvm/include/llvm/CodeGen/SwiftErrorValueTracking.h`
- Purpose: limited mem2reg-style tracker for `swifterror` values, promoting special memory values into vregs across machine basic blocks.
- Important symbols: `SwiftErrorValueTracking`, maps `VRegDefMap`, `VRegUpwardsUse`, `VRegDefUses`, function-level `SwiftErrorArg`/`SwiftErrorVals`, and workflow methods `setFunction`, `getOrCreateVReg*`, `createEntriesInEntryBlock`, `propagateVRegs`, `preassignVRegs`.
- Dependencies: `MachineFunction`, `MachineBasicBlock`, `MachineInstr`, IR `Function`/`Instruction`/`Value`, and target lowering/instr-info.
- Integration role: preserves Swift ABI `swifterror` semantics while shifting representation from memory to registers, synthesizing copies/phis as needed over CFG edges.
- Risks: keyed maps combine machine blocks and IR values, so consistency across lowering phases matters. The comment says only one `swifterror` argument is allowed; code assumes that invariant.
- Study note: this is specialized ABI support, not a generic SSA promotion pass.

## `sources/llvm-project/llvm/include/llvm/CodeGen/SwitchLoweringUtils.h`
- Purpose: shared data structures and algorithms for lowering `switch` into ranges, jump tables, bit tests, and compare/branch trees.
- Important symbols: `SwitchCG::CaseCluster`/`CaseClusterKind`, `CaseBlock`, `JumpTable`, `JumpTableHeader`, `BitTestBlock`, `SwitchWorkListItem`, and orchestrator base `SwitchLowering`.
- Dependencies: SelectionDAG types (`SDLoc`, `ISD::CondCode`, `MVT`), IR switch/cmp types, target lowering/machine data, branch probabilities, and profiling (`PSI`, `BFI`).
- Integration role: `SelectionDAGBuilder` and other lowering paths populate `SwitchCases`, `JTCases`, and `BitTestCases` using these helpers, then later emit target-specific CFG/code for the chosen form.
- Risks: `CaseBlock` uses a union of `ISD::CondCode` and GISel `PredInfoPair`, so producer/consumer must respect which lowering path is active. Probability-guided splitting and jump-table clustering depend on accurate profile data.
- Study note: comments document the interface boundary between switch analysis and actual code emission; `findJumpTables`, `findBitTestClusters`, and `computeSplitWorkItemInfo` are the main policy points.

## `sources/llvm-project/llvm/include/llvm/CodeGen/TailDuplication.h`
- Purpose: pass-manager wrappers for machine tail duplication.
- Important symbols: templated `TailDuplicatePassBase<DerivedT, PreRegAlloc>`, `EarlyTailDuplicatePass`, `TailDuplicatePass`, and explicit template instantiations.
- Dependencies: `MBFIWrapper`, `MachineFunction`, and machine pass manager.
- Integration role: exposes two variants, one pre-regalloc (`EarlyTailDuplicatePass`, clears `NoPHIs`) and one post-regalloc/general pass, both delegating actual logic to shared implementation.
- Risk: pass flavor matters because CFG edits before RA must maintain SSA/PHI correctness differently from later phases.

## `sources/llvm-project/llvm/include/llvm/CodeGen/TailDuplicator.h`
- Purpose: utility implementing the actual tail-duplication transformation used by passes and machine block placement.
- Important symbols: `TailDuplicator::initMF`, `tailDuplicateBlocks`, `shouldTailDuplicate`, `canTailDuplicate`, `tailDuplicateAndUpdate`, plus SSA maintenance state `SSAUpdateVRs` and `SSAUpdateVals`.
- Dependencies: target instruction/register info, branch probability info, profile summary, `MBFIWrapper`, machine register info, and machine CFG structures.
- Integration role: duplicates small tail blocks into predecessors, updates PHIs/SSA/copies/successors, and can remove dead blocks. Supports layout-sensitive and preregalloc-sensitive heuristics.
- Risks: correctness hinges on SSA updates and PHI rewrites (`processPHI`, `duplicateInstruction`, `updateSuccessorsPHIs`). Heuristic knobs like `TailDupSize`, `LayoutMode`, and `PreRegAlloc` materially change legality/profitability.
- Study note: the public API makes the pass a thin wrapper; most meaningful behavior is in this helper.

## `sources/llvm-project/llvm/include/llvm/CodeGen/TargetCallingConv.h`
- Purpose: defines backend-side calling-convention argument metadata containers.
- Important symbols: `ISD::ArgFlagsTy`, `InputArg`, and `OutputArg`.
- `ArgFlagsTy` is a compact bitfield record for extension kind, passing mode (`inreg`, `sret`, `byval`, `byref`, `inalloca`, `preallocated`), Swift/CFG-specific markers, HVA markers, vararg-ness, pointer-ness, consecutive-reg grouping, memory/original alignment, aggregate size, and pointer address space.
- ABI/binary relevance: this is one of the core contracts between IR argument lowering and target calling-convention assignment. `MemAlign`, `OrigAlign`, byval/byref sizes, and split-part offsets directly affect generated ABI layout.
- Risks: bitfield size is fixed by `static_assert(sizeof(*this) == 4 * sizeof(unsigned))`; adding flags is layout-sensitive. `InputArg`/`OutputArg` track legalized `MVT` and original `EVT`/IR `Type*`, so consumers must not confuse legalized and source-level types.
- Study note: `PartOffset` and `OrigArgIndex` are essential for understanding split aggregates and multi-register arguments.

## `sources/llvm-project/llvm/include/llvm/CodeGen/TargetFrameLowering.h`
- Purpose: abstract target interface for stack frame layout, prologue/epilogue emission, CFA/unwind rules, callee-save handling, and frame-index addressing.
- Important symbols: `TargetFrameLowering`, `StackDirection`, `SpillSlot`, `DwarfFrameBase`, stack alignment/realignment accessors, frame-object ordering hooks, callee-save APIs, `emitPrologue`/`emitEpilogue`, `hasFP`, frame-index reference methods, shrink-wrapping hooks, stack-probe/segmented-stack hooks, CFI fixup hooks, and stack-ID support.
- Dependencies: machine CFG, frame info, optimization remarks, type-size/alignment utilities, register scavenging, target register/instr info, and DWARF/CFI consumers.
- Integration role: this is the main target backend contract for physical stack layout and unwind-visible frame behavior. Nearly every machine function lowering path depends on it, especially PEI, shrink wrapping, statepoints, callee-save spill placement, and stack slot allocation.
- ABI/binary relevance: stack growth direction, entry alignment, local-area offset, callee-saved spill slot rules, frame-index base/offset computation, CFA register/offset, and prologue/epilogue emission are directly reflected in generated code and unwind metadata.
- Risks: many defaults are conservative or generic, but targets overriding one hook often need coherent overrides elsewhere (`hasReservedCallFrame`, `canSimplifyCallFramePseudos`, `getFrameIndexReference*`, CFI hooks, segmented stacks, shrink wrapping). Inconsistency here causes hard-to-debug unwind or stack corruption bugs.
- Study note: start with constructor invariants (`StackDir`, `StackAlignment`, `LocalAreaOffset`), then follow the PEI-facing hooks: callee-save determination, frame finalization callbacks, prologue/epilogue emission, and frame-index reference calculation.
