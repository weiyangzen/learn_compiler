## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleE500.td`
- Purpose: defines legacy itinerary-based scheduling for Freescale e500 and wraps it in `PPCE500Model`.
- Important symbols/config: `E500_*` `FuncUnit`s model dispatch, simple ALUs, branch, multiply/divide, and LSU; `E500_*_Bypass` model GPR/CR/divide forwarding; `PPCE500Itineraries` maps `IIC_*` classes to `InstrStage`, operand cycles, bypasses, and occasional micro-op counts.
- Dependencies/integration: depends on preexisting `IIC_*` itinerary classes from the PPC backend; `PPCE500Model` is selected through subtarget CPU scheduling data and used by the machine scheduler/cost heuristics.
- Risks/study notes: `CompleteModel = 0` means partial modeling; comments note optimistic/default latencies and variability (`IntDivW`, `LMW`, compare latencies), so consumers should treat these as heuristics, not exact hardware timing.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleE500mc.td`
- Purpose: itinerary model for the newer e500mc core, extending e500 with explicit FP resources and a more detailed complex fixed-point path.
- Important symbols/config: adds `E500mc_FPU_0`, `E500mc_CFX_0`, and `E500mc_CFX_DivBypass`; introduces `E500mc_FPR_Bypass`; expands coverage for FP loads/stores and FP arithmetic/divide itineraries.
- Dependencies/integration: same itinerary framework as e500, but tuned to `PPCE500mcModel`; intended to drive scheduling and instruction cost selection when the subtarget CPU is e500mc.
- Risks/study notes: still an incomplete model (`CompleteModel = 0`); divide and FP latencies are long and highly specific, while load latency in the `SchedMachineModel` remains an optimistic fallback overridden by itinerary operand cycles.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleE5500.td`
- Purpose: itinerary model for 64-bit e5500, broadly similar to e500mc but with widened integer/64-bit-specific operations.
- Important symbols/config: adds two-stage CFX (`E5500_CFX_0`, `E5500_CFX_1`), 64-bit integer ops like `IIC_IntDivD`, `IIC_IntMulHD`, `IIC_IntRotateD`, `IIC_LdStLD*`, `IIC_LdStSTD*`; `PPCE5500Model` raises `LoadLatency` to 6.
- Dependencies/integration: another `ProcessorItineraries`/`SchedMachineModel` pair wired through CPU selection; depends on the shared `IIC_*` taxonomy defined elsewhere in the PowerPC backend.
- Risks/study notes: comments expose variability in repeat rate and latency; some branch/SPR ops move from simple/branch units to `CFX`, so later schedule tuning must preserve these unit choices.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleG3.td`
- Purpose: minimal itinerary table for the classic G3/750 pipeline.
- Important symbols/config: defines only `FuncUnit`s and `G3Itineraries`; no bypass table and no `SchedMachineModel` block in this file.
- Dependencies/integration: old-style scheduling only, via `IIC_*` to `InstrStage` mappings; relies on external selection of this itinerary set by CPU name.
- Risks/study notes: very coarse-grained model, often one stage per instruction class with no operand-cycle detail; good for basic hazard grouping but weak for modern scheduler precision.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleG4.td`
- Purpose: itinerary model for G4/7400, extending G3 with AltiVec/vector resources.
- Important symbols/config: adds `G4_VPU`, `G4_VIU1`, `G4_VIU2`, `G4_VFPU`; covers vector classes such as `IIC_VecGeneral`, `IIC_VecFP`, `IIC_VecPerm`, `IIC_VecComplex`, plus vector loads/stores.
- Dependencies/integration: same legacy itinerary mechanism; integrates vector instruction classes into PPC scheduling without a newer machine model.
- Risks/study notes: no bypass or dispatch-port model, so vector/FP overlap is approximate; useful for understanding class-to-unit mapping more than exact throughput.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleG4Plus.td`
- Purpose: itinerary model for G4+ / 7450, with more integer execution width and updated latencies.
- Important symbols/config: four integer units (`G4P_IU1..IU4`), vector units, and longer explicit timings for memory, FP, and special-register ops; includes 64-bit-ish load/store classes like `LWA`, `STD`, `STDCX`.
- Dependencies/integration: selected by CPU directive/subtarget and used through old itinerary queries.
- Risks/study notes: still purely stage-count-based; several special instructions have `InstrStage<0>` or unusually large counts (`Sync`, `LMW`), which are heuristic encodings rather than literal pipeline occupancy.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleG5.td`
- Purpose: itinerary plus `SchedMachineModel` for G5/970, giving the older class-based tables a top-level issue/load/mispredict configuration.
- Important symbols/config: dual scalar FP pipes, vector units, many 64-bit classes (`IntDivD`, `LD`, `STD`, `LDARX`, `STDCX`); `G5Model` sets `IssueWidth = 4`, `LoadLatency = 3`, `MispredictPenalty = 16`.
- Dependencies/integration: combines legacy `InstrItinData` with a machine model object consumed by the scheduler and instruction-cost code.
- Risks/study notes: comments mark some entries as incomplete (`SLBIA`, `ISYNC` “needs work”); `CompleteModel = 0` confirms this is still partial despite the `SchedMachineModel` wrapper.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleP10.td`
- Purpose: autogenerated complete scheduling model for POWER10 using modern resource-based scheduling rather than itinerary classes.
- Important symbols/config: `P10Model` sets wide front-end limits and unsupported feature set; defines `ProcResource`s for execution groups, dispatch-slot resources, `SchedWriteRes` latency/release patterns, and `SchedReadAdvance`/`SchedReadVariant` forwarding aliases like `P10BF_Read`.
- Dependencies/integration: includes `P10InstrResources.td`, which presumably binds concrete instructions to these abstract resources; the model is used directly by the scheduler (`CompleteModel = 1`).
- Risks/study notes: autogenerated file should not be hand-edited; understanding it requires reading both dispatch rules (`P10W_DISP_*`) and included per-instruction mappings, otherwise resource names alone are not enough to infer opcode behavior.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleP7.td`
- Purpose: POWER7 resource-based scheduling model with explicit `InstRW` mappings for many concrete opcodes/regex groups.
- Important symbols/config: `P7Model` configures issue/load/mispredict/micro-op buffers and unsupported features; resources distinguish LSU/FXU/FPU/VMX/DFU/BRU/CRU plus dispatch ports; `InstRW` entries bind named instructions and regex classes to latency/resource combinations.
- Dependencies/integration: relies on backend opcode names and generated instruction definitions; chosen through subtarget scheduling model rather than `InstrItineraryData`.
- Risks/study notes: `CompleteModel = 0`, so unmapped or newer instructions may fall back poorly; heavy regex use means renaming opcodes can silently desynchronize schedule coverage.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleP8.td`
- Purpose: POWER8 resource model with detailed port sharing across fixed-point, load/store, VSX/VMX, crypto, and decimal FP.
- Important symbols/config: `P8Model` adds issue/micro-op buffer sizes and unsupported features; resources separate execution units from dispatch ports (`P8_PORT_*` and `P8_ISSUE_*`), then map opcode sets via `InstRW`.
- Dependencies/integration: depends on concrete PPC opcode names and regex groupings; includes AIX/ELF-relevant loads/stores, crypto ops, DFP, VSX direct moves, and vector permute/ALU classes.
- Risks/study notes: `CompleteModel = 0` and comments acknowledge workarounds/limitations, especially around non-P8 instruction listing and cracked-instruction dispatch; port/resource overlap is nuanced, so study both issue and execution resources together.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleP9.td`
- Purpose: complete POWER9 resource model with explicit dispatch-slice, issue-port, and execution-unit abstraction.
- Important symbols/config: `P9Model` sets wide front-end, load/mispredict, buffers, and unsupported features; defines dispatch resources (`DISPx*`, `DISP_*`), issue ports (`IP_*`), execution groups (`ALU`, `DIV`, `DP`, `LS`, `PM`, `DFU`, `BR`, `CY`), plus composite `WriteSequence`s for cracked multi-stage ops.
- Dependencies/integration: includes `P9InstrResources.td` for concrete instruction bindings; unlike older models, this one is marked `CompleteModel = 1`.
- Risks/study notes: comments distinguish fetch width from real dispatch width, which matters when interpreting `IssueWidth = 8`; one visible typo-like inconsistency is `P9_DP_26C_5` having `Latency = 22`, so this file merits cross-checking against generated resources before using values literally.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCSelectionDAGInfo.cpp`
- Purpose: PPC-specific `SelectionDAGTargetInfo` implementation for target node naming, selective node verification, and libc-style DAG helper lowering hooks.
- Important symbols/config: constructor passes generated node metadata `PPCGenSDNodeInfo`; `getTargetNodeName` only names a small subset of `PPCISD` opcodes; `verifyTargetNode` suppresses generic verification for known PPC multi-result/type-special nodes; `EmitTargetCodeFor*` mostly forwards to `SelectionDAG` helpers.
- Dependencies/integration: depends on `PPCGenSDNodeInfo.inc`, `PPCISD::NodeType`, and generic `SelectionDAG` helper APIs; instantiated by `PPCSubtarget`.
- Risks/study notes: verification exceptions are narrow and hard-coded, so adding new custom nodes may require updating this file; `EmitTargetCodeForStrcpy` special-cases `stpcpy` by delegating to the base target hook; there is a harmless stray extra `;` after `getMemccpy` return.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCSelectionDAGInfo.h`
- Purpose: declares PPC-specific DAG node enum extensions and the `PPCSelectionDAGInfo` hook surface.
- Important symbols/config: `PPCISD::NodeType` starts at `GENERATED_OPCODE_END` and adds custom nodes like `GlobalBaseReg`, `SRA_ADDZE`, `MFOCRF`, `READ_TIME_BASE`, `BDNZ/BDZ`, `PPC32_PICGOT`, `VADD_SPLAT`; class overrides verification and several libc-lowering entry points.
- Dependencies/integration: includes generated SDNode enum support and extends `SelectionDAGGenTargetInfo`; these node IDs are consumed by PPC isel/lowering code elsewhere.
- Risks/study notes: comments document semantic contracts for each node; enum order is ABI-internal but must stay stable relative to generated opcode space within the backend.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCSubtarget.cpp`
- Purpose: implements PPC subtarget construction, feature parsing/validation, scheduling policy, ABI queries, and GlobalISel component wiring.
- Important symbols/config: `initializeSubtargetDependencies`, `initializeEnvironment`, and `initSubtargetFeatures` derive default CPU/TuneCPU, set `InstrItins`, parse features, enforce feature legality, and establish stack alignment/endian/ABI constraints; scheduler hooks always enable machine scheduler and post-RA scheduler, optionally pipeliner via `ppc-enable-pipeliner`.
- Dependencies/integration: owns `PPCSelectionDAGInfo`, `PPCCallLowering`, `PPCLegalizerInfo`, `PPCRegisterBankInfo`, and instruction selector creation; queried heavily by `PPCTargetMachine` and passes for ABI/scheduling decisions.
- Risks/study notes: this is a major policy choke point, especially for AIX TLS attributes, SPE/FPU incompatibility, and code-model behavior; `InstrItins` are set before `ParseSubtargetFeatures`, so both itinerary and sched-model paths matter when tracing schedule selection.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCSubtarget.h`
- Purpose: declares the PPC subtarget state object and the backend-facing API for CPU features, ABI details, scheduling behavior, and GlobalISel services.
- Important symbols/config: stores generated feature booleans, `InstrItins`, `StackAlignment`, ABI/endian state, `HasPOPCNTD`, and owned helpers (`FrameLowering`, `InstrInfo`, `TLInfo`, DAG/GlobalISel info); exposes helpers for descriptor/TOC/thread pointer registers and per-ABI properties.
- Dependencies/integration: inherits `PPCGenSubtargetInfo`; used throughout PPC codegen to query instruction selection, calling convention, register allocation order, and scheduling policy.
- Risks/study notes: many convenience predicates encode ABI assumptions (`usesFunctionDescriptors`, TOC/thread-pointer registers); callers should prefer these helpers over open-coding ABI logic to avoid ELFv1/ELFv2/AIX divergence bugs.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCTLSDynamicCall.cpp`
- Purpose: late machine pass that expands pseudo TLS dynamic-access instructions into explicit call sequences, mainly to force `r3`/`x3` conventions and preserve CSE opportunities until late.
- Important symbols/config: `processBlock` recognizes several TLS pseudos (`ADDItlsgdLADDR*`, `ADDItlsldLADDR*`, AIX `TLSGDAIX*`, `TLSLDAIX*`, `GETtlsTpointer32AIX`, PC-relative `PADDI8pc`); inserts optional `ADJCALLSTACKDOWN/UP` fences, emits copies into ABI-fixed argument/result regs, and removes the original pseudo.
- Dependencies/integration: depends on `PPCInstrInfo`, `PPCSubtarget`, target opcodes/flags, `LiveIntervals`, and `SlotIndexes`; run from `PPCTargetMachine` pre-regalloc when PIC is enabled.
- Risks/study notes: lots of ABI-specific branching and legacy linker/compiler workarounds, especially AIX TOC/TLS ordering logic; modifying opcode forms here requires preserving register conventions and fence behavior or machine verifier/prologue scheduling failures can reappear.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCTOCRegDeps.cpp`
- Purpose: late machine pass that adds implicit TOC-register uses to `@toc@l` consumers to work around a linker optimization bug.
- Important symbols/config: `hasTOCLoReloc` detects explicit low-TOC opcodes (`LDtocL`, `ADDItocL8`, `LWZtocL`) or any operand flagged `PPCII::MO_TOC_LO`; `processBlock` appends an implicit use of `r2`/`x2`.
- Dependencies/integration: depends on PPC opcodes and target flags; enabled from `PPCTargetMachine` with `enable-ppc-extra-toc-reg-deps` and intended for position-independent code paths.
- Risks/study notes: this encodes ABI/linker bug compatibility, not architectural truth; removing it without linker-side guarantees can produce misoptimized TOC sequences across calls or TOC-pointer reloads.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCTargetMachine.cpp`
- Purpose: top-level PPC target registration, target-machine construction, subtarget caching, scheduler creation, and pass-pipeline assembly.
- Important symbols/config: defines many hidden `cl::opt` backend toggles; `LLVMInitializePowerPCTarget` registers targets and passes; helper functions compute feature-string additions, ABI, relocation model, code model, and scheduler instances; `PPCPassConfig` injects PPC-specific IR, ISel, MachineSSA, pre-regalloc, and pre-emit passes.
- Dependencies/integration: central integration point tying `PPCSubtarget`, object files, schedulers, DAG/GlobalISel, machine passes, and TTI together; `getSubtargetImpl` caches per-function subtargets keyed by CPU/TuneCPU/feature string plus soft-float.
- Risks/study notes: pipeline order matters a lot here, especially TLS fixup, TOC reg deps, CTR loops, VSX swap removal, and atomic pseudo expansion; `computeFSAdditions` mutates feature strings implicitly, so debugging feature mismatches requires checking both function attributes and these injected defaults.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCTargetMachine.h`
- Purpose: declares the PPC target-machine wrapper around LLVM’s `CodeGenTargetMachineImpl`.
- Important symbols/config: stores object-file lowering, ABI enum, endianness, glibc HWCAP tracking, and the per-function `SubtargetMap`; exposes scheduler factories, TTI, machine-function info creation, ABI/endian queries, and `isNoopAddrSpaceCast`.
- Dependencies/integration: owned by LLVM target registration and queried throughout codegen; delegates most policy to `PPCSubtarget` instances.
- Risks/study notes: intentionally deletes the parameterless `getSubtargetImpl()` to force per-function subtarget handling; this prevents subtle attribute-mismatch bugs but means callers must always supply a `Function`.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCTargetObjectFile.cpp`
- Purpose: PPC64 Linux ELF object-file customization, mainly around section selection and TLS debug expressions.
- Important symbols/config: `SelectSectionForGlobal` redirects some read-only constants with dynamic relocations to `ReadOnlyWithRel`; `getDebugThreadLocalSymbol` emits `DTPREL + 0x8000` as the debug TLS expression.
- Dependencies/integration: extends `TargetLoweringObjectFileELF`, uses PPC relocation variant `PPC::S_DTPREL`, and is selected by `createTLOF` in `PPCTargetMachine`.
- Risks/study notes: the section-selection logic is specifically about PPC64 SVR4 function descriptors in shared libraries; changing it without ABI context can break copy reloc/dynamic reloc behavior for function pointers.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCTargetObjectFile.h`
- Purpose: declares the PPC64 Linux-specific object-file lowering subclass.
- Important symbols/config: only three overrides: `Initialize`, `SelectSectionForGlobal`, and `getDebugThreadLocalSymbol`.
- Dependencies/integration: used by `PPCTargetMachine` for non-AIX PPC targets; inherits ELF lowering behavior and customizes only PPC-specific cases.
- Risks/study notes: small file, but its narrow interface means all PPC ELF object-file quirks funnel through these overrides or the base class, making it a good starting point for section/TLS debug issues.
