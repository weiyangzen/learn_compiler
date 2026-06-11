## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCPfmCounters.td`
- Purpose: TableGen description of default PowerPC perf counter bindings.
- Key symbols: `CpuCyclesPfmCounter` maps the logical cycle counter to `"CYCLES"`. `DefaultPfmCounters` sets `CycleCounter = CpuCyclesPfmCounter`. `PfmCountersDefaultBinding<DefaultPfmCounters>` installs it as the backend default.
- Dependencies: Relies on generic `PfmCounter`, `ProcPfmCounters`, and default-binding TableGen machinery defined elsewhere.
- Integration role: Feeds generated target metadata so tooling/codegen layers can name the PowerPC cycle counter consistently.
- Risks/study notes: Very small surface area; the main risk is drift between the string `"CYCLES"` and whatever the target perf tooling actually expects.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCPreEmitPeephole.cpp`
- Purpose: Late `MachineFunctionPass` that performs post-RA / pre-emit cleanups and target-specific peepholes after block placement and other late passes.
- Key symbols/config: `PPCPreEmitPeephole`; stats such as `NumRRConvertedInPreEmit`; CLI flags `ppc-pcrel-linker-opt`, `ppc-late-peephole`, `ppc-set-dscr`.
- Important transforms: `removeRedundantLIs()` deletes repeated `LI/LIS`-style defs while repairing kill/dead flags; `addLinkerOpt()` tags GOT-indirect PC-relative def/use pairs with temporary symbols and implicit def/use barriers; `removeAccPrimeUnprime()` removes dead `XXMTACC`/`XXMFACC` pairs; main loop also removes `UNENCODED_NOP`, self-copies, converts reg+reg ops to immediate form, folds frame offsets, and removes compares when record forms can feed users.
- Branch simplification: Rewrites `BC`/`BCn` fed by `CRSET`/`CRUNSET`, potentially deleting the branch, making it unconditional, and dropping the CR producer if no longer live in successors.
- Dependencies: `PPCInstrInfo`, `PPCSubtarget`, `TargetRegisterInfo`, `RegisterScavenging`, `MCContext`, machine CFG/successor mutation APIs, and `getCRFromCRBit()` from register info headers.
- Integration role: Final machine IR polish before emission; it also injects a DSCR setup sequence into externally linked `main` when requested.
- Risks/study notes: This code is very kill/dead-flag sensitive and mutates CFG/instruction lists in place. The linker-opt path depends on exact operand positions (`operand(2)` for PC-relative memops), so opcode/operand format changes are fragile. The DSCR insertion scavenges a free GPR only in `main`; failure degrades to a warning.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCPrepareIFuncsOnAIX.cpp`
- Purpose: Module pass that prepares AIX ifunc lowering by materializing metadata-carrying globals for each `GlobalIFunc`.
- Key symbols: `PPCPrepareIFuncsOnAIX`; per-ifunc global prefix `__update_`; section `__ifunc_sec`; constructor symbol `__init_ifuncs`; stat `NumIFuncs`.
- Implementation: For each ifunc, builds a private global `{ ptr @ifunc, ptr @resolver }`, aligns it to preferred pointer alignment, places it in `__ifunc_sec`, and attaches `MD_implicit_ref` metadata to keep the update record and constructor live.
- Dependencies: LLVM IR `Module`, `GlobalIFunc`, `FunctionType`, `GlobalVariable`, `ConstantStruct`, AIX descriptor semantics noted in comments, and `DataLayout`.
- Integration role: Bridges IR-level ifuncs to AIX’s descriptor-based runtime initialization scheme expected later in codegen/link.
- Risks/study notes: The pass assumes the constructor implementation exists elsewhere and that metadata-driven liveness is honored downstream. Comments state AIX function addresses are descriptor addresses; that ABI assumption is central to correctness.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCReduceCRLogicals.cpp`
- Purpose: `MachineFunctionPass` that reduces expensive CR-bit logical operations, mainly by restructuring control flow around binary CR ops.
- Key symbols: `PPCReduceCRLogicals`; helper struct `CRLogicalOpInfo`; `splitMBB()`, `updatePHIs()`, `addIncomingValuesToPHIs()`, `computeBranchTargetAndInversion()`.
- Core algorithm: Collect CR logicals, classify them by arity/use shape, trace through one level of `COPY`, and for eligible single-use binary ops feeding branches, move defs near the branch and split the block so the branch can test an input CR bit directly.
- Supported split opcodes: `CROR`, `CRAND`, `CRNOR`, `CRNAND`, `CRORC`, `CRANDC`. Other logicals are recognized for stats/analysis but not block-split transformed.
- Dependencies: `MachineRegisterInfo`, `MachineBranchProbabilityInfo`, `MachineDominatorTree`, `PPCInstrInfo`, SSA machine form, successor/PHI maintenance, and PPC branch opcodes `BC/BCn/BCLR/BCLRn`.
- Integration role: Control-flow canonicalization for PPC CR usage; it trades extra blocks/branches for lower CR-logical latency on targets where CR ops are bottlenecks.
- Risks/study notes: The pass assumes SSA and exactly two successors when splitting. `lookThroughCRCopy()` only handles a common single-copy shape, not general copy chains. PHI updates are manually maintained and therefore easy to break if split logic changes.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCRegisterClasses.td`
- Purpose: TableGen helper layer that factors common patterns for PowerPC register classes and register operands.
- Key symbols: `PPCRegisterClass`, `PPCNonAllocatableRegisterClass`, `PPCRegisterClassWithSize`, `PPCRegisterClassWithPriority`, `PPCGPRRegisterClass`, `PPCRegOperandOnly`, `PPCRegOperand`.
- Important configuration: `PPCGPRRegisterClass` embeds ABI-dependent alternative allocation orders via `AltOrders` and `AltOrderSelect` calling `PPCSubtarget::getGPRAllocationOrderIdx()`.
- Dependencies: Generic TableGen `RegisterClass`, `RegisterOperand`, `AsmOperandClass`, and string metaprogramming operators like `!cast`, `!strconcat`, `!tolower`.
- Integration role: Shared building blocks used heavily by `PPCRegisterInfo.td`, `...MMA.td`, and `...DMR.td`; it keeps register/operand declarations uniform.
- Risks/study notes: Operand naming and parser class naming conventions are coupled; `PPCRegOperandOnly` assumes `PPCReg<RCName>AsmOperand` exists.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCRegisterInfo.cpp`
- Purpose: Main PowerPC `TargetRegisterInfo` implementation covering register classes, reserved regs, call-preserved masks, frame-index elimination, scavenging needs, and lowering of many PPC-specific spill/restore pseudos.
- Key symbols/config: `PPCRegisterInfo`; command-line opts such as `ppc-use-base-pointer`, `ppc-enable-gpr-to-vsr-spills`, `ppc-max-crbit-spill-dist`; `ImmToIdxMap` translating immediate-form ops to indexed forms.
- Register/ABI policy: `getCalleeSavedRegs()`, `getCallPreservedMask()`, `getReservedRegs()`, `getRegPressureLimit()`, and `getLargestLegalSuperClass()` encode large amounts of ABI-, ISA-, and feature-specific behavior for AIX/SVR4, 32/64-bit, Altivec/VSX/MMA, paired vector memops, and PC-relative calls.
- Frame/lowering logic: `eliminateFrameIndex()` is the central dispatcher. It lowers pseudos such as `DYNALLOC`, `SPILL_CR`, `SPILL_CRBIT`, `SPILL_ACC/UACC`, `SPILL_WACC`, `SPILL_DMR[P]`, `SPILL_QUADWORD`, may rewrite `LXVP/STXVP` to prefixed forms, and falls back to indexed-form address materialization when offsets do not fit.
- Spill/restore details: CR/CR-bit lowering uses `MFOCRF/MTOCRF`, `SETB/SETNBC`, and bit rotates; MMA/DMR lowering uses `XXMTACC/XXMFACC`, `DMXXEXTFDMR512`, `DMXXINSTDMR512`, `LXVP/STXVP`, with explicit endianness-sensitive slot layout.
- Allocation hints: `getRegAllocationHints()` steers related `ACC`/`UACC`/`VSRp` values toward physically corresponding registers, reducing invalid or expensive cross-representation copies.
- Dependencies: `PPCFrameLowering`, `PPCMachineFunctionInfo`, `PPCInstrInfo`, `PPCSubtarget`, `VirtRegMap`, `RegisterScavenging`, machine frame APIs, and generated register info.
- Integration role: This is the core backend bridge from abstract frame/register semantics to real PPC register usage and machine instructions.
- Risks/study notes: This file is ABI-dense and subregister/endianness-sensitive. Offset legality and indexed-form rewriting depend on opcode-specific alignment rules. Pseudo lowering often assumes specific register encodings (`ACC0` arithmetic, CR-bit numbering), so future register-file changes must be audited here first.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCRegisterInfo.h`
- Purpose: Public interface for the PowerPC register-info implementation plus a CR-bit helper.
- Key symbols: inline `getCRFromCRBit()` maps `CRx{LT,GT,EQ,UN}` to `CRx`; class `PPCRegisterInfo` exposes frame-index elimination, spill pseudo lowering, base-register support, allocation hints, and mask queries.
- Dependencies: Generated `PPCGenRegisterInfo.inc`, `PPCMCTargetDesc`, `DenseMap`, and many LLVM codegen types via forward declarations/inherited signatures.
- Integration role: Declares the contract implemented in `PPCRegisterInfo.cpp` and used across the PPC backend.
- Risks/study notes: `getCRFromCRBit()` hardcodes all 32 bit registers; any CR naming/schema change must update both this helper and users like peephole/reduction passes.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCRegisterInfo.td`
- Purpose: Primary TableGen definition of the PPC register file, subregister indices, register classes, register operands, and memory/predicate operand forms.
- Key symbols/config: subregs like `sub_lt`, `sub_vsx0`, `sub_pair0`; register classes `GPRC`, `G8RC`, `VRRC`, `VSRC`, `CRBITRC`, `CRRC`, `G8pRC`; special pseudo-registers `ZERO/ZERO8`, `FP/FP8`, `BP/BP8`, `RM`.
- Register modeling: Defines GPR/GP8/FPR/VF/VR/VSRL/CR/CRBIT/VSR pairs/GP8 pairs with Dwarf numbers, aliases, and subregister relationships. Includes `PPCRegisterInfoMMA.td` and `PPCRegisterInfoDMR.td` to extend the file with MMA/DMR registers.
- Allocation-order behavior: Several classes embed alt orders for ELFv2/AIX or R0-exclusion semantics; `CRBITRC`/`CRRC` use `AltOrderSelect` tied to `PPCFunctionInfo::isNonVolatileCRDisabled()`.
- Operand layer: Defines parser-facing `RegisterOperand`s for each register class plus memory operands (`memri`, `memrr`, `memri34`, etc.) and predicate operand `pred`.
- Dependencies: `PPCOperands.td`, `PPCRegisterClasses.td`, and later-included MMA/DMR fragments.
- Integration role: Major source for generated register/operand metadata consumed by instruction definitions, asm parser/printer, register allocator, and `PPCGenRegisterInfo`.
- Risks/study notes: Many C++ paths in `PPCRegisterInfo.cpp` assume exact class names, register numbering, and subreg topology from this file. Operand parser classes are coupled to assembler predicate methods.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCRegisterInfoDMR.td`
- Purpose: TableGen extension defining Dense Math Register (DMR) hierarchy and operand classes.
- Key symbols: subregs `sub_dmrrow0`, `sub_wacc_lo`, `sub_dmr0`; registers `DMRROW*`, `DMRROWp*`, `WACC*`, `WACC_HI*`, `DMR*`, `DMRp*`; classes `DMRROWRC`, `DMRRC`, `DMRpRC`.
- Register structure: Models a 1024-bit `DMR` as `{WACC, WACC_HI}`, each WACC as pairs of DMR-row pairs, and `DMRp` as consecutive DMR pairs.
- Dependencies: Uses base `PPCReg` and `PPCRegisterClassWithSize` from earlier TableGen files; operand declarations reuse `PPCRegOperand` and the ACC asm operand class for `wacc`/`wacc_hi`.
- Integration role: Supplies the generated register topology that `PPCRegisterInfo.cpp`’s DMR spill/restore lowering depends on, especially subregs like `sub_wacc_lo`, `sub_dmr1`.
- Risks/study notes: The endianness- and offset-sensitive DMR spill code in C++ assumes this exact decomposition of DMR into two WACCs and eight 128-bit rows.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCRegisterInfoMMA.td`
- Purpose: TableGen extension for MMA accumulator register modeling.
- Key symbols: subregs `sub_pair0`, `sub_pair1`; registers `ACC0-7`, `UACC0-7`, `SPEACC`; classes `ACCRC`, `UACCRC`, `VSRpRC`; operands `acc`, `uacc`, `vsrpevenrc`.
- Register semantics: `ACC` represents primed accumulators, `UACC` unprimed accumulators sharing the same underlying paired-VSR structure; comments explain why the allocator must distinguish them.
- Allocation behavior: `ACCRC` gets highest priority, `UACCRC` slightly lower, `VSRpRC` is ordered to reduce interference with accumulators and favor upper VSX space first.
- Dependencies: Builds directly on VSR pair definitions from `PPCRegisterInfo.td` and operand helpers from `PPCRegisterClasses.td`.
- Integration role: Drives allocator behavior and enables C++ logic for accumulator copy/spill lowering and hint generation.
- Risks/study notes: Priority comments and actual numeric priorities must stay coherent with allocator expectations. C++ code assumes `ACCn`, `UACCn`, and `VSRpn` numbering correspond arithmetically.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCSchedPredicates.td`
- Purpose: Auto-generated scheduling predicate definitions used by PPC scheduler models.
- Key symbols: `P10W_BF_7C_Pred`, `P10W_CY_7C_Pred`, `P10W_MM_10C_Pred`, each a `MCSchedPredicate<CheckOpcode<[... ]>>`.
- Content: Large opcode lists classify instructions by pipeline/latency buckets for Power10 write resources: BF 7-cycle, CY 7-cycle, MM 10-cycle.
- Dependencies: Consumed by Power10 schedule descriptions included later via `PPCSchedule.td`; depends on opcode names from `PPCInstrInfo.td`.
- Integration role: Lets schedule models express predicates once and reuse them in itinerary/resource rules.
- Risks/study notes: Because it is generated and list-driven, the main maintenance risk is opcode-list staleness or accidental duplication. There are visible duplicates (`VEXPTEFP`, `XXMFACC`) that are harmless but signal generator output quality more than hand-tuned intent.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCSchedule.td`
- Purpose: Central schedule/include hub for PPC itinerary classes and per-processor schedule files.
- Key symbols: many `InstrItinClass` defs (`IIC_IntSimple`, `IIC_LdStLoad`, `IIC_FPDivD`, etc.), then includes for `PPCInstrInfo.td`, predicates, and all processor schedule fragments.
- Dependencies: Every processor-specific schedule file relies on the shared itinerary class names declared here.
- Integration role: Normalizes scheduling vocabulary across G3/G4/G5/P7/P8/P9/P10/A2/E500/etc. and wires in generated predicate support.
- Risks/study notes: Adding new opclasses requires coordination across all schedule fragments or they will fall back to incomplete/default modeling.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCSchedule440.td`
- Purpose: Detailed itinerary and machine-model description for PPC 440 / 450-style cores.
- Key symbols/config: functional units such as `P440_DISS1`, `P440_IRACC`, `P440_AGEN`, `P440_FWB`; bypasses `P440_GPR_Bypass`, `P440_FPR_Bypass`; `PPC440Itineraries`; `PPC440Model`.
- Modeling style: Multi-stage itineraries capture dispatch, register access, execution, cache, and writeback phases. Comments document special holds for `lwarx/stwcx.`, sync-like instructions, and floating-point pipeline behavior.
- Dependencies: Uses shared `IIC_*` classes from `PPCSchedule.td`.
- Integration role: Supplies instruction latency/resource data and coarse machine-model parameters (`IssueWidth = 2`, `LoadLatency = 5`, `CompleteModel = 0`) for scheduling and heuristics.
- Risks/study notes: This is explicitly a partial model (`CompleteModel = 0`) and mixes core 440 comments with Blue Gene FP assumptions. Correctness is not at risk, but performance tuning quality depends on these approximations.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleA2.td`
- Purpose: Itinerary and machine-model description for IBM A2 cores.
- Key symbols/config: functional units `A2_XU` and `A2_FU`; `PPCA2Itineraries`; `PPCA2Model`.
- Modeling style: Much simpler than 440; nearly all ops are single-stage itineraries with latency expressed via operand cycles, including large fixed costs for divides, square roots, and reservation-based atomics.
- Dependencies: Uses the same shared `IIC_*` classes declared in `PPCSchedule.td`.
- Integration role: Feeds A2-specific scheduling/cost heuristics with `IssueWidth = 1`, `LoadLatency = 6`, and `MispredictPenalty = 13`.
- Risks/study notes: Also marked incomplete (`CompleteModel = 0`). Load/store and atomic timings are policy choices rather than exhaustive microarchitectural modeling, so performance investigations should treat them as heuristic inputs, not ground truth.
