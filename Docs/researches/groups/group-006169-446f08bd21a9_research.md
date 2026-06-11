## `sources/llvm-project/llvm/include/llvm/CodeGen/BasicTTIImpl.h`
- Purpose: CRTP base for target `TargetTransformInfo` implementations built on target-independent CodeGen plus `TargetLowering`/`TargetSubtargetInfo`. It supplies broad default cost modeling and legality answers so backends only override target-specific behavior.
- Important symbols: `BasicTTIImplBase<T>`, `BasicTTIImpl`, helper cost routines for shuffles, scalarization, masked memory, legalization, reductions, intrinsics, casts, interleaved memory, and loop unrolling. `getST()` and `getTLI()` are required hooks in the derived type.
- Dependencies: heavy on LLVM IR, TTI, `TargetLowering`, `TargetMachine`, `TargetSubtargetInfo`, vector type utilities, `RTLIB`, and loop/analysis APIs. Many methods delegate to `getTLI()` or recursively to `thisT()` for target overrides.
- Integration role: this is the common “fallback TTI” layer used by backends to answer optimizer questions about legality, profitability, instruction cost, memory cost, vectorization, reductions, intrinsics, cache/prefetch behavior, and loop transforms.
- Risks: much of the model is heuristic and intentionally rough. Many paths assume scalarization when unsupported, frequently return `InstructionCost::getInvalid()` for scalable vectors, and encode fixed constants like call cost `10`, register width `32`, split cost `1`, FP arithmetic multiplier `2`, etc. Those defaults are safe as generic estimates but can materially mislead optimization if a backend does not override them.
- Study notes: key patterns are “legal/promote/custom/expand” branching via `TargetLowering`, recursive scalar fallback, and shuffle classification via masks (`improveShuffleKindFromMask`). The intrinsic cost logic is especially central: it maps many LLVM intrinsics to ISD ops, expansion recipes, or libcall approximations.

## `sources/llvm-project/llvm/include/llvm/CodeGen/BranchFoldingPass.h`
- Purpose: declares the MIR `BranchFolderPass`, a new-pass-manager machine pass for branch folding/tail merging.
- Important symbols: `BranchFolderPass`, constructor flag `EnableTailMerge`, `run`, and `getRequiredProperties()` requiring `MachineFunctionProperties().setNoPHIs()`.
- Dependencies: `MachinePassManager.h` only; implementation details live elsewhere.
- Integration role: pass manager entry point for CFG simplification after PHIs are removed; the explicit property requirement documents its legal insertion point in the machine pipeline.
- Risks: this header exposes only one tuning knob, so behavior is mostly opaque here; callers must respect the no-PHI precondition.
- Study notes: useful as pipeline metadata rather than algorithm description.

## `sources/llvm-project/llvm/include/llvm/CodeGen/BranchRelaxation.h`
- Purpose: declares `BranchRelaxationPass`, a required MIR pass.
- Important symbols: `BranchRelaxationPass : RequiredPassInfoMixin`, `run(MachineFunction &, MachineFunctionAnalysisManager &)`.
- Dependencies: `MachinePassManager.h`.
- Integration role: pass-manager handle for target branch relaxation after code size/layout decisions make actual branch reachability known.
- Risks: no stated required properties in the header, so ordering constraints must be learned from pipeline construction/implementation.
- Study notes: this file is intentionally minimal; its significance is that branch relaxation is mandatory in the NPM machine pipeline.

## `sources/llvm-project/llvm/include/llvm/CodeGen/ByteProvider.h`
- Purpose: generic utility to track provenance of individual bytes in combine patterns, especially SelectionDAG load combining.
- Important symbols: template `ByteProvider<ISelOp>`, optional `Src`, `DestOffset`, `SrcOffset`, factories `getSrc` and `getConstantZero`, predicates `isConstantZero`, `hasSrc`, `hasSameSrc`, equality operator.
- Dependencies: `std::optional`, type traits, `is_detected`, and a compile-time requirement that `ISelOp` exposes `getOpcode()`.
- Integration role: lightweight data carrier for reasoning about byte origin through combine transformations without requiring full bit-provenance machinery.
- Risks: `getConstantZero()` hardcodes offsets to zero, so consumers must not interpret offsets for zero-source providers as meaningful. The compile-time contract only checks `getOpcode`, not broader semantic suitability.
- Study notes: the `Src == nullopt` convention is the core design choice; “zero” is represented as absence of a producing op.

## `sources/llvm-project/llvm/include/llvm/CodeGen/CFIFixup.h`
- Purpose: declares the legacy pass-manager `CFIFixup` machine pass for inserting CFI remember/restore style fixups.
- Important symbols: `CFIFixup : MachineFunctionPass`, static `ID`, `getAnalysisUsage()` preserving all analyses, `runOnMachineFunction`.
- Dependencies: legacy PM headers `MachineFunctionPass.h` and `InitializePasses.h`.
- Integration role: late machine pass hook for unwinding/debug-frame correctness without advertising transformations to analyses.
- Risks: legacy PM only; preservation claim means implementations must avoid invalidating machine analyses.
- Study notes: header shows this pass is intended as a non-structural fixup layer.

## `sources/llvm-project/llvm/include/llvm/CodeGen/CFIInstBuilder.h`
- Purpose: helper for creating MIR `CFI_INSTRUCTION` records with correct DWARF register numbering and insertion point handling.
- Important symbols: `CFIInstBuilder`, constructors from `MachineBasicBlock` or pointer, `setInsertPoint`, `insertCFIInst`, and convenience builders like `buildDefCFA`, `buildOffset`, `buildRestore`, `buildEscape`, `buildNegateRAState`.
- Dependencies: `MachineInstrBuilder`, `TargetInstrInfo`, `TargetRegisterInfo`, `MCDwarf`, and cached `TargetOpcode::CFI_INSTRUCTION`.
- Integration role: reduces repeated boilerplate in frame lowering/unwind-info emission code and centralizes the `IsEH` register-numbering choice.
- Risks: uses default-initialized `MIMetadata`, so no debug location is attached. Wrong `IsEH` selection would encode incorrect DWARF register numbers for `.debug_frame` vs `.eh_frame`.
- Study notes: this is purely a construction utility; all emitted instructions become frame indices through `MF.addFrameInst(CFIInst)`.

## `sources/llvm-project/llvm/include/llvm/CodeGen/CMakeLists.txt`
- Purpose: generates value-type tables for CodeGen headers.
- Important symbols/configuration: `LLVM_TARGET_DEFINITIONS` points at `include/llvm/CodeGen/ValueTypes.td`; `tablegen(LLVM GenVT.inc -gen-vt)` emits `GenVT.inc`; `add_public_tablegen_target(vt_gen)` exposes the generation target.
- Dependencies: LLVM TableGen build infrastructure.
- Integration role: build-time source generation for value-type definitions consumed by CodeGen.
- Risks: path is anchored at `${PROJECT_SOURCE_DIR}`; build correctness depends on the expected source tree layout.
- Study notes: tiny file, but it identifies `ValueTypes.td` as an ABI-relevant generated-data source.

## `sources/llvm-project/llvm/include/llvm/CodeGen/CSEConfigBase.h`
- Purpose: narrow interface for configuring GlobalISel common-subexpression elimination from code that cannot depend on GlobalISel directly.
- Important symbols: `CSEConfigBase`, virtual destructor, `virtual bool shouldCSEOpc(unsigned Opc)` defaulting to `false`.
- Dependencies: none beyond basic C++.
- Integration role: abstraction boundary between `TargetPassConfig`/CodeGen and GISel CSE analysis; specifically intended for generic opcodes.
- Risks: default implementation disables CSE participation unless a derived config explicitly enables opcodes.
- Study notes: the header comment explains the layering constraint; this file exists because CodeGen cannot depend upward on the GlobalISel library.

## `sources/llvm-project/llvm/include/llvm/CodeGen/CalcSpillWeights.h`
- Purpose: declares spill-weight normalization and `VirtRegAuxInfo`, which computes spill weights and allocation hints for virtual registers.
- Important symbols: free `normalizeSpillWeight`, class `VirtRegAuxInfo`, methods `calculateSpillWeightAndHint`, `calculateSpillWeightsAndHints`, `copyHint`, `isRematerializable`, `allUsesAvailableAt`, and protected `weightCalcHelper`/`normalize`.
- Dependencies: live interval/register-allocation infrastructure (`SlotIndexes`, `LiveIntervals`, `VirtRegMap`, `MachineLoopInfo`, `MachineBlockFrequencyInfo`, `ProfileSummaryInfo`).
- Integration role: shared register-allocation utility feeding heuristics for spilling and hinting.
- Risks: normalization formula intentionally dampens small-interval slot-gap artifacts with `25 * SlotIndex::InstrDist`; tuning errors here directly affect allocator quality. Header comment has a typo in “returnexd”, suggesting this area may not be frequently edited.
- Study notes: the design allows subclass overrides of `normalize`, so targets or allocators can adjust policy without replacing the broader helper.

## `sources/llvm-project/llvm/include/llvm/CodeGen/CallingConvLower.h`
- Purpose: core calling-convention lowering API for assigning arguments/returns to registers, stack slots, or target-defined pending locations.
- Important symbols: `CCValAssign` with `LocInfo` and `std::variant` storage, `ForwardedRegister`, `CCAssignFn`, `CCCustomFn`, and the large stateful allocator `CCState`.
- Dependencies: `Register`, `TargetCallingConv`, IR calling-conv enums, alignment utilities, `MVT`, machine-function context, and ISD arg metadata.
- Integration role: central target-independent framework used by backends’ calling-convention assignment functions for formals, returns, calls, varargs, byval handling, musttail forwarding, and compatibility checks.
- Risks: correctness depends on disciplined use of `MarkAllocated`/`MarkUnallocated`, shadow registers, negative stack offsets, byval bookkeeping, and pending locs. `CCValAssign` can represent an unresolved “pending” location with target-dependent `ExtraInfo`, so misuse can silently break lowering contracts.
- Study notes: `AnalyzeArgumentsSecondPass` is notable for explicitly re-running assignment with `SecArgPass` and then stable-merging locs by original value number. `CCState` is the main file to study for ABI mechanics.

## `sources/llvm-project/llvm/include/llvm/CodeGen/CodeGenCommonISel.h`
- Purpose: declares utilities shared by SelectionDAG and GlobalISel, mainly stack protector emission support plus a few generic lowering helpers.
- Important symbols: `StackProtectorDescriptor`, `initialize/reset` methods, `findSplitPointForStackProtector`, `invertFPClassTestIfSimpler`, `salvageDebugInfoForDbgValue`.
- Dependencies: `MachineBasicBlock`, `TargetInstrInfo`, MIR debug info, and FP class enums.
- Integration role: common abstraction for emitting stack-protector checks late enough to preserve tail-call decisions while remaining largely target-independent.
- Risks: the stack-protector flow is stateful across BBs/functions (`ParentMBB`, `SuccessMBB`, `FailureMBB`); incorrect reset discipline would miswire CFG edges. The split-point helper exists specifically because physical-register terminator sequences cannot be naively moved across blocks.
- Study notes: the long comment is important; it explains why stack-protector generation moved from IR structure changes to ISel/MIR-level block manipulation.

## `sources/llvm-project/llvm/include/llvm/CodeGen/CodeGenPrepare.h`
- Purpose: declares the IR `CodeGenPreparePass`.
- Important symbols: `CodeGenPreparePass`, stored `const TargetMachine *TM`, constructor from `TargetMachine`, `run(Function &, FunctionAnalysisManager &)`.
- Dependencies: IR pass manager and `TargetMachine`.
- Integration role: target-aware IR cleanup/preparation step before instruction selection.
- Risks: optional-pass mixin means pipeline owners choose whether to schedule it; behavior and preserved analyses are not visible here.
- Study notes: minimal declaration; target dependence is explicit through the stored `TM`.

## `sources/llvm-project/llvm/include/llvm/CodeGen/CodeGenTargetMachineImpl.h`
- Purpose: shared `TargetMachine` implementation for targets using LLVM’s generic CodeGen pipeline.
- Important symbols: `CodeGenTargetMachineImpl`, protected constructor, `initAsmInfo`, overridable `reset`, overrides for `getTargetTransformInfo`, `createPassConfig`, `addPassesToEmitFile`, `addPassesToEmitMC`, `addAsmPrinter`, `createMCStreamer`, plus helper `getEffectiveCodeModel`.
- Dependencies: `TargetMachine`, pass manager, MC streaming, and compiler support.
- Integration role: base class that connects target frontends to target-independent codegen/asm-emission plumbing.
- Risks: `getEffectiveCodeModel` fatally rejects `Tiny` and `Kernel` unless a target overrides policy, so targets needing those models must not rely on the helper unchanged.
- Study notes: this file is the main handoff point between target description and generic codegen pipeline construction.

## `sources/llvm-project/llvm/include/llvm/CodeGen/CommandFlags.h`
- Purpose: shared command-line flag interface for codegen-related LLVM tools.
- Important symbols/configuration: many `codegen::get...` accessors for architecture, CPU/features, relocation/code model, FP modes, sectioning, TLS, debug/unwind options, statistics, and `TargetOptions`; registration helpers `RegisterCodeGenFlags`, `RegisterMTuneFlag`, `RegisterSaveStatsFlag`; helpers `InitTargetOptionsFromCodeGenFlags`, `setFunctionAttributes`, `createTargetMachineForTriple`, stats enable/save APIs.
- Dependencies: `TargetOptions`, `CodeGen.h`, module/function IR types, triples, and target machine creation.
- Integration role: centralizes tool-facing codegen option registration and translation into `TargetOptions`/function attributes so `llc`, `opt`, and similar tools stay aligned.
- Risks: very wide API surface; option interactions and triple-dependent defaults are hidden in implementation. Callers that skip `InitTargetOptionsFromCodeGenFlags` or attribute setters can silently diverge from CLI expectations.
- Study notes: this header is effectively the public configuration seam for standalone codegen tooling.

## `sources/llvm-project/llvm/include/llvm/CodeGen/ComplexDeinterleavingPass.h`
- Purpose: declares an IR pass that recognizes complex-number/deinterleaving patterns and replaces them with target-specific intrinsics.
- Important symbols: `ComplexDeinterleavingPass`, enums `ComplexDeinterleavingOperation` and `ComplexDeinterleavingRotation`.
- Dependencies: IR pass manager and `TargetMachine`.
- Integration role: target-aware pre-isel transform specializing complex arithmetic patterns into backend-recognizable forms.
- Risks: enum includes both real backend-facing operations and internal analysis states (`Deinterleave`, `Splat`, `Reduction*`); consumers must distinguish them correctly.
- Study notes: the operation enum doubles as a compact vocabulary for the pass’s internal graph/state model.

## `sources/llvm-project/llvm/include/llvm/CodeGen/CostTable.h`
- Purpose: generic small helpers for target cost-table lookup.
- Important symbols: `CostTblEntryT`, `CostTblEntry`, `CostTableLookup`, `TypeConversionCostTblEntryT`, `TypeConversionCostTblEntry`, `ConvertCostTableLookup`.
- Dependencies: `ArrayRef`, `find_if`, and `MVT::SimpleValueType`.
- Integration role: lightweight utility used by backend cost models to search static instruction/type cost tables.
- Risks: lookups are linear scans; acceptable for small static tables, but not suited for large generated tables without additional indexing.
- Study notes: overloads accepting C arrays are only template-deduction helpers; the real logic is the `ArrayRef` version.

## `sources/llvm-project/llvm/include/llvm/CodeGen/DAGCombine.h`
- Purpose: defines `CombineLevel`, the SelectionDAG combine phase enum.
- Important symbols: `BeforeLegalizeTypes`, `AfterLegalizeTypes`, `AfterLegalizeVectorOps`, `AfterLegalizeDAG`.
- Dependencies: none.
- Integration role: shared phase identifier for DAG-combine logic and hooks.
- Risks: none in the header itself; semantic meaning depends on pipeline stage ordering elsewhere.
- Study notes: tiny but foundational vocabulary for SelectionDAG transforms.

## `sources/llvm-project/llvm/include/llvm/CodeGen/DFAPacketizer.h`
- Purpose: declares DFA-based VLIW packetization infrastructure, including DAG scheduling support, resource tracking, and packet formation APIs.
- Important symbols: `DefaultVLIWScheduler`, `DFAPacketizer`, `VLIWPacketizerList`; methods for schedule construction, mutations, resource reservation/query, packetization, dependency pruning, solo-instruction handling, and alias checks.
- Dependencies: `MachineBasicBlock`, `ScheduleDAGInstrs`, `ScheduleDAGMutation`, `Automaton<uint64_t>`, itinerary data, AA, loop info, and scheduling units.
- Integration role: reusable target-independent shell for VLIW backends to implement packetizers using generated DFA automata from scheduling descriptions.
- Risks: packet legality depends on both DFA resource state and dependence pruning hooks. Default virtuals are conservative (`isSoloInstruction` returns true, legality hooks return false), so targets must override meaningfully. Resource transcription is optional; `getUsedResources` only makes sense after enabling tracking.
- Study notes: there are two layers: `DFAPacketizer` models FU availability, while `VLIWPacketizerList` coordinates CFG-local packet construction and DAG dependence reasoning.

## `sources/llvm-project/llvm/include/llvm/CodeGen/DIE.h`
- Purpose: main DWARF Debug Information Entry data model for abbreviations, values, DIE trees, location/block payloads, and unit ownership.
- Important symbols: `DIEAbbrevData`, `DIEAbbrev`, `DIEAbbrevSet`, value wrappers (`DIEInteger`, `DIEExpr`, `DIELabel`, `DIEString`, `DIEEntry`, `DIELocList`, etc.), tagged union `DIEValue`, intrusive list machinery, `DIEValueList`, `DIE`, `DIEUnit`, `DIELoc`, `DIEBlock`.
- Dependencies: DWARF enums/forms, string pool, assembler symbols/expressions, folding sets, bump allocation, intrusive containers, and `DIEValue.def`.
- Integration role: core in-memory representation used by DWARF emission to unique abbreviations, compute offsets/sizes, manage DIE hierarchies, and serialize attribute values.
- Risks: heavily optimized storage with manual lifetime management and intrusive lists; correctness depends on bump allocation and the custom tagged-union dispatch. The visible local modifications inside `DIEValueList` (`replaceValue`, `deleteValue`, marked by `zr33`) extend mutability of value lists and could affect invariants if callers replace attributes after abbreviation/offset computation.
- Study notes: `DIEValue` is the most important abstraction to follow, especially how `DIEValue.def` drives type handling. `DIE::computeOffsetsAndAbbrevs` and `DIEAbbrevSet::uniqueAbbreviation` are central for emission order and abbreviation deduplication.

## `sources/llvm-project/llvm/include/llvm/CodeGen/DIEValue.def`
- Purpose: X-macro list of all `DIEValue` payload kinds.
- Important symbols: macro dispatch over `Integer`, `String`, `Expr`, `Label`, `BaseTypeRef`, `Delta`, `Entry`, `Block`, `Loc`, `LocList`, `InlineString`, `AddrOffset`.
- Dependencies: intended inclusion by `DIE.h` with `HANDLE_DIEVALUE*` macros defined.
- Integration role: single source of truth for `DIEValue` type enumeration, constructors, accessors, and destruction/copy logic generated in `DIE.h`.
- Risks: adding/removing a type here changes every macro-expanded switch and storage path in `DIEValue`; mismatches are compile-time dangerous but usually caught quickly.
- Study notes: this file is purely metaprogramming infrastructure, but it governs the full `DIEValue` variant surface.
