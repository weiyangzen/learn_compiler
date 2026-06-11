## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonQFPOptimizer.cpp`
Purpose: post-isel/pre-DCE MachineFunction pass that rewrites HVX floating-point ops to consume qfloat-producing operands directly, replacing IEEE/HF/SF variants with `_mix` or full qfloat variants and then erasing the original arithmetic instruction. Key symbols are `QFPInstMap`, `DisableQFOptimizer`, `DisableQFOptForMul`, and the three helpers `optimizeQfp`, `optimizeQfpOneOp`, `optimizeQfpTwoOp`.

Dependencies/integration: relies on `HexagonSubtarget`, `HexagonInstrInfo`, `MachineRegisterInfo::getVRegDef`, and opcode families such as `V6_vconv_*`, `V6_vadd_*`, `V6_vsub_*`, `V6_vmpy_*`; it only runs when HVX v68+ ops and packetization are enabled, and it preserves liveness by rebuilding instructions with explicit kill-state handling. Risks/study notes: it assumes unique virtual-register defs, explicitly does not handle PHI defs well, has special handling for WR-class producers and non-commutative `vsub`, skips mul by default, and leaves dead conversions for later elimination rather than removing them here.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonRDFOpt.cpp`
Purpose: RDF-based post-RA optimization pass combining copy propagation (`HexagonCP`) and dead code elimination (`HexagonDCE`) on a `DataFlowGraph` built from machine code with no virtual registers. Important behavior: `HexagonCP::interpretAsCopy` treats `A2_tfr`, zero-add `A2_addi`, and `A2_combinew` as copy/equality relations; `HexagonDCE::rewrite` can convert post-increment loads/stores into offset forms when the update def is dead.

Dependencies/integration: requires dominator tree and dominance frontier, uses `RDFGraph`, `RDFLiveness`, `RDFCopy`, and `RDFDeadCode`, and recomputes live-ins/kills after changes. Risks/study notes: `runOnMachineFunction` returns `false` unconditionally even if `Changed` is true, which means pass-manager change reporting is suppressed; the pass is gated by command-line limits (`hexagon-rdf-limit`, `rdf-bb-limit`) and assumes no-vreg machine code.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonRegisterInfo.cpp`
Purpose: concrete target register-info implementation covering reserved/caller/callee-saved sets, frame-index elimination, coalescing policy, frame/stack register selection, and pseudo-to-real subregister mapping. Important symbols include hidden tuning knobs `hexagon-frame-index-search-range` and `hexagon-frame-index-reuse-limit`, plus logic for fake HVX pair-order registers (`VF*`, `VFR*`) and reserved architectural/system/guest registers.

Dependencies/integration: works with `HexagonMachineFunctionInfo`, `HexagonSubtarget`, `HexagonFrameLowering`, `LiveIntervals`, `LiveRegUnits`, and generated register classes from TableGen. Risks/study notes: frame-index elimination aggressively reuses synthesized `A2_addi` bases and rewrites vector offsets for HVX addressing limits, so correctness depends on offset validity and liveness checks; `shouldCoalesce` explicitly avoids extending HVX pair live ranges across calls to reduce costly pair spills.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonRegisterInfo.h`
Purpose: public interface for Hexagon register-info behavior exposed to the rest of codegen. Important API points are frame-index elimination, scavenging requirements, coalescing policy, frame/stack register queries, Hexagon-specific subregister translation, caller-saved queries by register class, and helpers for global/fake/EH-return save registers.

Dependencies/integration: extends generated `HexagonGenRegisterInfo`; the nested `Hexagon::ps_sub_lo/ps_sub_hi` enum provides target-generic pseudo subreg indices that `getHexagonSubRegIndex` maps onto concrete TableGen indices. Study note: this header is the contract tying register semantics in `.td` files to runtime codegen decisions in `HexagonRegisterInfo.cpp`.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonRegisterInfo.td`
Purpose: TableGen source of the Hexagon register file, subregister indices, DWARF mappings, fake HVX pair-order registers, and all register classes used by instruction selection, allocation, and ABI logic. Important definitions include scalar `R*`/`D*`/`P*`, control/system/guest registers, HVX vectors `V*`, vector pairs `W*` and reversed pairs `WR*`, quads `VQ*`, and register classes like `IntRegs`, `DoubleRegs`, `HvxVR`, `HvxWR`, `HvxQR`, `HvxVQR`, `CtrRegs`, `SysRegs`, and `HexagonCSR`.

Dependencies/integration: feeds generated register info consumed by `HexagonRegisterInfo`, scheduling, MIR parsing/YAML, and ABI preservation masks. Risks/study notes: comments call out aliasing hazards around `USR`/`C8` and reversed vector-pair registers; reserved-control-register handling must stay in sync with `HexagonRegisterInfo.cpp`, and register-class ordering is intentionally tuned for allocation preference.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonSchedule.td`
Purpose: top-level scheduling-model aggregator defining base bypasses, scalar/HVX functional units, combined CVI units, pseudo itinerary classes, and inclusion order for all generated/dependent schedule fragments. Important configuration is the global unit set (`SLOT0..3`, `SLOT_ENDLOOP`, `CVI_*`) and `HexagonComboFuncsV60`, which models composite HVX resource groups.

Dependencies/integration: includes scalar/HVX dependency itineraries and one per-architecture schedule file from V5 through V81. Study note: this file is the central stitching point for itinerary-based scheduling, so architecture-specific `.td` models below only supply deltas/assemblies rather than redefining the global resource taxonomy.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV5.td`
Purpose: V5-specific scheduling model with basic pseudo itineraries and two explicit load/store classes for slot0/1. Important symbols are `HexagonV5PseudoItin`, `HexagonV5ItinList`, `HexagonItinerariesV5`, and `HexagonModelV5` with `IssueWidth = 4`, `LoadLatency = 1`, `CompleteModel = 0`.

Dependencies/integration: composes `DepScalarItinV5` with pseudo entries and exposes a `ProcessorItineraries` object used by the subtarget. Study note: this is a minimal scalar-era model, without HVX resources.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV55.td`
Purpose: V55 scheduling update over V5, still itinerary-based but with explicit per-itinerary latency arrays for pseudo/load/store forms and endloop. Important symbols mirror V5: `HexagonV55PseudoItin`, `HexagonV55ItinList`, `HexagonItinerariesV55`, `HexagonModelV55`.

Dependencies/integration: composes `DepScalarItinV55`; retains 4-wide issue and incomplete model status. Study note: compared with V5, the visible change is richer latency annotation rather than a new unit topology.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV60.td`
Purpose: first full HVX-era schedule model, documenting scalar slot capabilities and CVI vector pipelines, then assembling scalar/HVX dependency and legacy itinerary fragments into `HexagonModelV60`. Important symbols are `HexagonV60ItinList`, `HexagonItinerariesV60`, and the large resource list including `CVI_XLSHF`, `CVI_MPY01`, `CVI_ALL`, `CVI_ALL_NOMEM`, and `CVI_ZW`.

Dependencies/integration: consumes `DepScalarItinV60`, `ScalarItin`, `DepHVXItinV60`, `HVXItin`, and `PseudoItin`. Study note: the extensive block comment is effectively architecture documentation for what later schedule models inherit structurally.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV62.td`
Purpose: V62 itinerary assembly, mostly a composition file rather than a new resource definition file. Important symbols are `HexagonV62ItinList`, `HexagonItinerariesV62`, and `HexagonModelV62`.

Dependencies/integration: combines `DepScalarItinV62`, `ScalarItin`, `DepHVXItinV62`, `HVXItin`, and `PseudoItin` against the same V60-era resource set. Study note: comments indicate `ScalarItin` persists only for a small set of legacy instructions.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV65.td`
Purpose: V65 schedule assembly for scalar/HVX/pseudo itineraries. Important symbols are `HexagonV65ItinList`, `HexagonItinerariesV65`, and `HexagonModelV65` with unchanged 4-wide issue and load latency 1.

Dependencies/integration: composed from `DepScalarItinV65`, `ScalarItin`, `DepHVXItinV65`, `HVXItin`, and `PseudoItin`. Study note: the file is mostly a version binding layer; real timing/resource detail is elsewhere.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV66.td`
Purpose: V66 schedule assembly, structurally identical to V65 but binding to V66 dependency itineraries. Important symbols are `HexagonV66ItinList`, `HexagonItinerariesV66`, `HexagonModelV66`.

Dependencies/integration: uses `DepScalarItinV66` and `DepHVXItinV66` with common legacy itinerary fragments. Study note: this is another thin version-wrapper over shared schedule machinery.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV67.td`
Purpose: V67 schedule assembly. Important symbols are `HexagonV67ItinList`, `HexagonItinerariesV67`, and `HexagonModelV67`.

Dependencies/integration: notably reuses `DepScalarItinV66` and `DepHVXItinV66` rather than V67-specific dependency lists. Risks/study notes: that reuse is either intentional compatibility or a maintenance trap, so V67 timing changes would need auditing here first.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV67T.td`
Purpose: tiny-core V67 scheduling model with a narrower 3-issue machine and custom pseudo/load/store itineraries that only use `SLOT0`, `SLOT2`, and `SLOT3` meaningfully. Important symbols are `HexagonV67TPseudoItin`, `HexagonV67TItinList`, `HexagonItinerariesV67T`, `HexagonModelV67T`.

Dependencies/integration: combines `DepScalarItinV67T` with `DepHVXItinV67` and common HVX itineraries. Study note: unlike the full cores, this file materially changes issue width and slot availability, so it matters to packetization and scheduler heuristics.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV68.td`
Purpose: V68 schedule assembly for the first qfloat-capable HVX generation in this subset, though the file itself only wires itinerary lists. Important symbols are `HexagonV68ItinList`, `HexagonItinerariesV68`, `HexagonModelV68`.

Dependencies/integration: uses `DepScalarItinV68`, `DepHVXItinV68`, plus shared legacy/pseudo itineraries and the common resource set. Study note: subtarget logic elsewhere keys qfloat enablement off v68+, so this schedule model is part of that generation boundary even without explicit qfloat mentions here.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV69.td`
Purpose: V69 schedule assembly. Important symbols are `HexagonV69ItinList`, `HexagonItinerariesV69`, `HexagonModelV69`.

Dependencies/integration: uses `DepScalarItinV69` and `DepHVXItinV69` on the standard resource list. Risk/study note: header comments still use the older University of Illinois license banner format, unlike adjacent Apache-2-with-exception files; that is a metadata inconsistency worth noticing in repo archaeology.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV71.td`
Purpose: V71 full-core schedule assembly. Important symbols are `HexagonV71ItinList`, `HexagonItinerariesV71`, and `HexagonModelV71`.

Dependencies/integration: binds `DepScalarItinV71` and `DepHVXItinV71` into the common resource model. Study note: functionally another version-selector file; architecture-specific cost behavior lives in the dependency itinerary includes.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV71T.td`
Purpose: V71 tiny-core schedule model, analogous to V67T with 3-wide issue and custom pseudo/load/store timing. Important symbols are `HexagonV71TPseudoItin`, `HexagonV71TItinList`, `HexagonItinerariesV71T`, `HexagonModelV71T`.

Dependencies/integration: combines `DepScalarItinV71T`, `DepHVXItinV71`, and shared HVX itineraries. Study note: tiny-core models are the main place in this subset where issue width differs from 4, so they matter for subtarget-specific scheduling behavior.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV73.td`
Purpose: V73 schedule assembly. Important symbols are `HexagonV73ItinList`, `HexagonItinerariesV73`, `HexagonModelV73`.

Dependencies/integration: uses `DepScalarItinV73` and `DepHVXItinV73` plus common legacy/pseudo itinerary fragments. Study note: only composition is visible here; comments indicate some lingering old scalar/HVX itineraries are still required.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV75.td`
Purpose: V75 schedule assembly with the same top-level model shape as recent full cores. Important symbols are `HexagonV75ItinList`, `HexagonItinerariesV75`, `HexagonModelV75`.

Dependencies/integration: binds `DepScalarItinV75` and `DepHVXItinV75`. Study note: another architecture tag file; any real V75 behavior changes must be in the included dep-itinerary sources, not here.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV79.td`
Purpose: V79 schedule assembly. Important symbols are `HexagonV79ItinList`, `HexagonItinerariesV79`, `HexagonModelV79`.

Dependencies/integration: uses `DepScalarItinV79` and `DepHVXItinV79` on the standard Hexagon/HVX unit set. Study note: no explicit resource comment block here, so readers need `HexagonSchedule.td` and included dep files for detail.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV81.td`
Purpose: V81 schedule assembly for the newest architecture visible in this subset. Important symbols are `HexagonV81ItinList`, `HexagonItinerariesV81`, `HexagonModelV81`.

Dependencies/integration: binds `DepScalarItinV81` and `DepHVXItinV81`; V81 is also referenced elsewhere as the threshold for bf16-capable HVX element types. Study note: this file itself remains a thin model wrapper despite V81 feature additions in other components.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonSelectionDAGInfo.cpp`
Purpose: target SelectionDAG info implementation providing node-name lookup, target-node verification exceptions, and memcpy lowering customization. Important symbols are `HexagonGenSDNodeInfo`, `getTargetNodeName`, `verifyTargetNode`, and `EmitTargetCodeForMemcpy`.

Dependencies/integration: uses `HexagonISD` node enum, `SelectionDAG`, subtarget long-call settings, and libcall plumbing through `RTLIB::HEXAGON_MEMCPY_LIKELY_ALIGNED_MIN32BYTES_MULT8BYTES`. Risks/study notes: custom memcpy lowering only triggers for constant-size, aligned, non-inlineable copies of size at least 32 and divisible by 8, and it silently falls back if the libcall implementation is unsupported.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonSelectionDAGInfo.h`
Purpose: declares Hexagon-specific SelectionDAG nodes and the `HexagonSelectionDAGInfo` interface. Important symbols are `HexagonISD::NodeType` entries such as `CALLR`, predicate/vector conversion ops (`D2P`, `P2D`, `V2Q`, `Q2V`), legalization wrappers `TL_EXTEND`/`TL_TRUNCATE`, and markers `TYPECAST`/`ISEL`.

Dependencies/integration: extends `SelectionDAGGenTargetInfo` and generated SDNode enums from `HexagonGenSDNodeInfo.inc`. Study note: comments around `TL_EXTEND`/`TL_TRUNCATE` are important because they explain a non-obvious legalization strategy: intentionally blocking DAG folding so type legalization can proceed in single-step form.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonSplitConst32AndConst64.cpp`
Purpose: post-RA pass that expands `CONST32` and `CONST64` pseudos into concrete transfer instructions when small-data mode is disabled, avoiding the register-allocation problem that would arise if this were done earlier. Important behavior: `CONST32` becomes `A2_tfrsi`; `CONST64` writes `isub_lo` and `isub_hi` halves separately using `TargetRegisterInfo::getSubReg`.

Dependencies/integration: runs only when `useSmallData()` is false or object-file small-data support is disabled; it requires `NoVRegs` machine code and is inserted in pre-sched2. Risks/study notes: high/low splitting is purely 32-bit word decomposition, so any semantic constraints about sign/constant extenders are deferred to later codegen stages.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonSplitDouble.cpp`
Purpose: MachineFunction pass that partitions splittable virtual 64-bit integer registers and rewrites profitable partitions into pairs of 32-bit virtual registers, reducing pressure/spill costs for some double-register code patterns. Important symbols/configuration are hidden opts `max-hsdr`, `hsdr-no-mem`, `hsdr-split-all`; core mechanisms are partitioning by non-fixed uses, loop-induction detection, profitability scoring, and instruction-specific splitters for loads/stores, immediates, combines, sign-extend, shifts, and `S2_asl_i_p_or`.

Dependencies/integration: depends on `MachineLoopInfo`, `HexagonInstrInfo`, `HexagonRegisterInfo`, `MachineRegisterInfo`, and double/int register classes; fixed instructions are left intact and bridged with `REG_SEQUENCE`. Risks/study notes: support is intentionally narrow and conservative, volatile/atomic memory ops are excluded, profitability heuristics are hand-tuned and can penalize loop induction usage, and unsupported opcodes hit `llvm_unreachable`, so any new 64-bit pattern needs explicit splitter coverage.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonSubtarget.cpp`
Purpose: runtime subtarget implementation handling CPU/feature parsing, automatic HVX-qfloat enablement, scheduler mutations, dependency-latency adjustment, HVX type classification, and opcode-to-intrinsic mapping. Important symbols/configuration include hidden opts for scheduling behavior (`enable-bsb-sched`, `enable-cur-sched`, `disable-hexagon-misched`, `sched-preds-closer`, `sched-retval-optimization`, `hexagon-check-bank-conflict`) and mutation classes `UsrOverflowMutation`, `HVXMemLatencyMutation`, `CallMutation`, and `BankConflictMutation`.

Dependencies/integration: ties together generated subtarget info, `HexagonInstrInfo`, `HexagonRegisterInfo`, scheduling DAG APIs, `Hexagon_MC` helpers, and HVX/architecture feature bits. Risks/study notes: it auto-adds `+hvx-qfloat` when HVX version is v68+ unless the feature was explicitly set, warns only in debug about simultaneous qfloat and IEEE HVX FP, rewrites scheduling latencies aggressively for `.new`-style zero-latency bundling, and bank-conflict avoidance only uses simple same-base/offset-bit heuristics.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonSubtarget.h`
Purpose: declaration of the Hexagon subtarget state and its scheduling/type-query surface. Important fields are feature booleans for HVX widths, packetization, long calls, small data, IEEE/qfloat HVX FP, and architecture-version members `HexagonArchVersion`/`HexagonHVXVersion`; important APIs include architecture predicates (`hasV*Ops`, `useHVXV*Ops`), scheduler hooks, HVX type classification, vector-length/alignment queries, and intrinsic lookup.

Dependencies/integration: owns `HexagonInstrInfo`, `HexagonTargetLowering`, `HexagonSelectionDAGInfo`, `HexagonFrameLowering`, and itinerary data; nested mutation structs declared here are instantiated in the scheduler and target machine. Study note: this header is the central feature contract used throughout the target, especially for generation gating such as qfloat, bf16, and tiny-core behavior.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonTargetMachine.cpp`
Purpose: Hexagon target-machine implementation, pass registration, machine scheduler construction, per-function subtarget selection, MIR/YAML support, and backend pass-pipeline wiring. Important configuration is extensive hidden `cl::opt` gating for backend passes and behaviors (`rdf-opt`, `rdf-bb-limit`, `disable-hsdr`, `hexagon-cext`, `hexagon-eif`, `hexagon-loop-prefetch`, etc.), plus `createVLIWMachineSched` which builds the custom scheduler with Hexagon mutations.

Dependencies/integration: registers all Hexagon passes in `LLVMInitializeHexagonTarget`, creates `HexagonTargetObjectFile`/`HexagonSubtarget`, hooks PassBuilder callbacks for loop idiom recognition and vector loop-carried reuse, and defines `HexagonPassConfig` methods (`addIRPasses`, `addInstSelector`, `addPreRegAlloc`, `addPostRegAlloc`, `addPreSched2`, `addPreEmitPass`). Risks/study notes: pass ordering is critical here, e.g. `HexagonSplitDoubleRegs` after ISel, RDF after RA, `HexagonSplitConst32AndConst64` before final scheduling, and packetization is mandatory even at `-O0`.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonTargetMachine.h`
Purpose: declaration of the target-machine class wrapping object-file lowering, the default subtarget, a per-CPU/feature subtarget cache, scheduler construction, TTI exposure, MIR/YAML conversion, and pass-config creation. Important APIs are `getSubtargetImpl`, `registerPassBuilderCallbacks`, `createPassConfig`, `createMachineFunctionInfo`, and `createMachineScheduler`.

Dependencies/integration: derives from `CodeGenTargetMachineImpl`, holds `HexagonSubtarget` and `HexagonTargetObjectFile`, and serves as the top-level entry point for backend setup. Study note: the mutable `SubtargetMap` makes function attributes materially affect codegen configuration.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonTargetObjectFile.cpp`
Purpose: Hexagon ELF object-file lowering with custom small-data placement, explicit-section handling, jump-table/lookup-table placement, and section-suffix sorting by smallest addressable element size. Important configuration is `hexagon-small-data-threshold`, `mno-sort-sda`, `hexagon-statics-in-small-data`, `trace-gv-placement`, `hexagon-emit-jt-text`, and `hexagon-emit-lut-text`.

Dependencies/integration: extends `TargetLoweringObjectFileELF`, creates `.sdata`/`.sbss`, consults `TargetMachine` PIC/data-section flags, and is queried by `HexagonSplitConst32AndConst64` and target-machine setup. Risks/study notes: small-data eligibility excludes constants, arrays, opaque structs, and over-threshold sizes unless an explicit small-data section is already present; section sorting relies on declaration type shape rather than real access patterns, and lookup tables only move into text when they are used by exactly one function.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonTargetObjectFile.h`
Purpose: interface for Hexagon-specific ELF section selection and small-data policy. Important APIs are `SelectSectionForGlobal`, `getExplicitSectionGlobal`, `isGlobalInSmallSection`, `isSmallDataEnabled`, `getSmallDataSize`, `shouldPutJumpTableInFunctionSection`, and `getLutUsedFunction`.

Dependencies/integration: derives from `TargetLoweringObjectFileELF` and stores dedicated `.sdata`/`.sbss` section handles. Study note: private helpers split policy between size discovery, small-section selection, and lookup-table placement, matching the implementation layering in the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonTargetTransformInfo.cpp`
Purpose: Hexagon-specific TTI implementation guiding scalar/loop/vector optimizations, especially HVX auto-vectorization, masked memory legality, vector costs, peeling/unrolling, and lookup-table emission. Important configuration is `hexagon-autohvx`, `hexagon-allow-scatter-gather-hvx`, `force-hvx-float`, `hexagon-emit-lookup-tables`, and `hexagon-masked-vmem`; `FloatFactor` inflates floating-point vectorization cost.

Dependencies/integration: uses `HexagonSubtarget`, generic TTI hooks, loop peeling/unrolling utilities, and pre-isel HVX type checks via `ST.isTypeForHVX`. Risks/study notes: HVX vectorization is opt-in via `hexagon-autohvx`, non-HVX FP vectors are often treated as prohibitively expensive, masked gather/scatter legality is tightly shape/alignment constrained, and several costs are heuristic constants rather than true cycle models.
