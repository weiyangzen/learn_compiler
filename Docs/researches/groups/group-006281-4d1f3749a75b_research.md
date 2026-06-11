## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/LegalizerInfo.cpp`
- Purpose: implements the core GlobalISel legality query path, turning opcode/type/MMO queries into `LegalizeActionStep`s and validating that target rule tables are coherent.
- Important symbols: `DisableGISelLegalityCheck`, `VerboseVerifyLegalizerInfo`, `operator<<(LegalizeAction)`, `LegalityQuery::print`, `LegalizeRuleSet::apply`, `verifyTypeIdxsCoverage`, `verifyImmIdxsCoverage`, `LegalizerInfo::getAction`, `verify`, and `machineFunctionIsIllegal`.
- Dependencies: `MachineInstr`, `MachineRegisterInfo`, `MCInstrInfo`, `LLT`, `LegalizeRuleSet`, `TargetOpcode`; falls back to `getLegacyLegalizerInfo()` when no GlobalISel rule exists.
- Integration role: this is the legality oracle used by later GlobalISel passes, including pre/post-legalizer transforms and debug verification; `machineFunctionIsIllegal` is the cross-pass “is this MIR still legal?” helper.
- Risks: many checks are `#ifndef NDEBUG` only; rule aliasing forbids alias chains; rule verification assumes dense type/imm indices starting at 0; `G_UNMERGE_VALUES` needs bespoke type extraction, so odd operand layouts are easy to mishandle.
- Study notes: follow the path `MachineInstr -> collected LLTs/MMOs -> LegalityQuery -> RuleSet::apply`; the sanity helpers show what a target rule is allowed to mutate without creating trivial legalization loops.

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/LoadStoreOpt.cpp`
- Purpose: implements a generic MIR memory optimization pass that merges adjacent stores and recognizes “wide value split into trunc-stores” patterns.
- Important symbols: `NumStoresMerged`, `MaxStoreSizeToForm`, `GISelAddressing::getPointerInfo`, `aliasIsKnownForLoadStore`, `instMayAlias`, `StoreMergeCandidate`, `mergeStores`, `doSingleStoreMerge`, `mergeTruncStore`, `initializeStoreMergeTargetInfo`, `isLegalOrBeforeLegalizer`.
- Dependencies: `AliasAnalysis`, `MemoryLocation`, `GenericMachineInstrs`, `LegalizerInfo`, `TargetLowering`, `MachineIRBuilder`, `Utils`, `DataLayout`; legality checks are target- and address-space-sensitive.
- Integration role: runs as a `MachineFunctionPass` in GlobalISel, querying legal store widths before creating widened stores and emitting optimization remarks for successful merges.
- Risks: adjacent-store merging currently only succeeds for constant payloads; alias analysis is intentionally conservative around atomics, scalable sizes, and nontrivial addressing; trunc-store search is bounded (`MaxInstsToCheck = 10`) and block-local, so it misses longer-distance opportunities.
- Study notes: there are really two optimizers here: bottom-up candidate grouping for plain adjacent stores, and pattern matching for trunc/shift sequences; both rely on `GStore`/`GLoadStore` wrappers and MMO metadata staying precise.

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/Localizer.cpp`
- Purpose: moves or duplicates selected generic instructions closer to their uses to shorten live ranges, mainly for cheap/rematerializable defs such as entry-block constants.
- Important symbols: `isLocalUse`, `getNumPhiUses`, `localizeInterBlock`, `localizeIntraBlock`, `LocalizedSetVecT`, and the `PhiThreshold = 2` heuristic.
- Dependencies: `TargetTransformInfoWrapperPass`, `TargetLowering::shouldLocalize`, `GenericMachineInstrs`, `Utils`, `MachineRegisterInfo`.
- Integration role: works after IR translation / early GlobalISel formation, first cloning defs into user blocks, then sinking already-localized defs within a block.
- Risks: only the entry block is scanned for inter-block localization; code assumes one-def instructions; PHI duplication is heuristic and may increase code size; correctness depends heavily on target `shouldLocalize` only approving safe instructions to move/clone.
- Study notes: the pass memoizes one localized clone per `(MBB, original-reg)` pair, so multiple nonlocal uses in the same block reuse a single remat instead of cloning repeatedly.

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/LostDebugLocObserver.cpp`
- Purpose: tracks whether debug locations from changed/erased instructions reappear on replacement instructions between checkpoints.
- Important symbols: `analyzeDebugLocations`, `checkpoint`, `createdInstr`, `erasingInstr`, `changingInstr`, `changedInstr`, and `irTranslatorNeverAddsLocations`.
- Dependencies: `MachineInstr`, `DebugLoc`, debug logging via `DEBUG_WITH_TYPE`, small pointer sets; the lost-location counter is maintained externally via the class definition/header.
- Integration role: acts as a GISel change observer for transforms that want cheap debug-info regression detection without a full verifier pass.
- Risks: line-0 locations are treated as covering all remaining lost locations; only instructions registered through observer callbacks are considered potential carriers; the “IRTranslator never adds locations” whitelist is policy embedded in code.
- Study notes: `changingInstr`/`changedInstr` is the key pair for in-place mutation, while `erasingInstr` records locations that must later be “rediscovered” on created or rewritten instructions.

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/MachineFloatingPointPredicateUtils.cpp`
- Purpose: provides MachineIR-specific specializations for shared floating-point predicate utilities.
- Important symbols: template specializations of `queryDenormalMode`, `lookThroughFAbs`, and `matchConstantFloat`.
- Dependencies: `MIPatternMatch`, `MachineRegisterInfo`, `LowLevelTypeUtils`, `MachineSSAContext`, `ConstantFP`.
- Integration role: adapts generic FP predicate reasoning to `MachineFunction`/virtual-register form, so callers can ask denormal/constant/`fabs` questions uniformly across IR layers.
- Risks: matching is intentionally narrow; only direct `G_FABS` and `G_FCONSTANT` forms are recognized here, so extra copies/casts must be handled by higher-level callers if needed.
- Study notes: this file is glue, not policy; the interesting behavior lives in the shared utility templates and the MIR matchers it delegates to.

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/MachineIRBuilder.cpp`
- Purpose: implements the central builder API for constructing generic Machine IR, plus debug/value/memory/vector/atomic/intrinsic helpers and debug-assert validation.
- Important symbols: `setMF`, `buildInstrNoInsert`, `insertInstr`, `build*DbgValue`, `buildFrameIndex`, `buildGlobalValue`, `buildConstant`/`buildFConstant`, `buildLoad`/`buildStore`, vector merge/unmerge/build/shuffle helpers, atomic builders, and the final `buildInstr(...)` validator switch.
- Dependencies: `MachineFunction`, `MachineInstrBuilder`, `MachineRegisterInfo`, `TargetInstrInfo`, `TargetLowering`, `TargetOpcodes`, LLVM IR constants/metadata.
- Integration role: this is the common construction layer used by GlobalISel legalization, combines, selection, and optimization passes; it centralizes MMO creation and operand/type checks.
- Risks: most structural validation is `assert`-only; some helpers intentionally clear debug locations on synthesized constants/step/vscale instructions; pointer-materialization helpers can alias the result to the base register on zero offsets; several comments note incomplete legality/address-cast handling.
- Study notes: the big `buildInstr` switch is the contract surface for operand shape/type invariants; when researching a builder bug, inspect both the specific helper and the generic validator path it funnels into.

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/RegBankSelect.cpp`
- Purpose: assigns register banks to generic virtual registers, either with a default fast mapping or a costed greedy search that may insert repair code.
- Important symbols: `RegBankSelectMode`, `ImpossibleRepairCost`, `assignmentMatch`, `repairReg`, `getRepairCost`, `findBestMapping`, `computeMapping`, `applyMapping`, `assignInstr`, `assignRegisterBanks`, `checkFunctionIsLegal`, and nested `RepairingPlacement` / `InsertPoint` / `MappingCost`.
- Dependencies: `RegisterBankInfo`, `TargetRegisterInfo`, `MachineBlockFrequencyInfo`, `MachineBranchProbabilityInfo`, `LegalizerInfo`, `Utils`, `MachineOptimizationRemarkEmitter`.
- Integration role: this is the main GlobalISel regbank-assignment pass between legalization and target instruction selection; it also performs legality checking in debug builds before mapping.
- Risks: several repair paths are incomplete or fatal (`multiple insertion points`, split-between-terminators, irregular breakdown repair); the greedy cost model is approximate and overflow-aware rather than exact; edge-splitting logic is constrained by legacy MIR terminator representation assumptions.
- Study notes: the core workflow is “enumerate target mappings -> compute operand repair placements/cost -> apply chosen mapping via `RegisterBankInfo::applyMapping`”; `RepairingPlacement` is where most control-flow-sensitive complexity lives.

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/Utils.cpp`
- Purpose: collects shared GlobalISel helpers for register constraints, diagnostics, constant/value analysis, vector splitting/merging, dead-instruction cleanup, debug salvage, poison/undef reasoning, and low-level type algebra.
- Important symbols: `constrainOperandRegClass`, `constrainSelectedInstRegOperands`, `reportGISelFailure`, `getIConstantVRegValWithLookThrough`, `getFConstantVRegValWithLookThrough`, `extractParts`, `extractVectorParts`, `ConstantFold*` helpers, `isKnownToBeAPowerOfTwo`, `getLCMType`/`getCoverTy`/`getGCDType`, `eraseInstrs`, `salvageDebugInfo`, `canCreateUndefOrPoison`, `isGuaranteedNotToBe*`, `GIConstant::getConstant`, `GFConstant::getConstant`.
- Dependencies: very broad: GISel observers, `MachineIRBuilder`, `MIPatternMatch`, `RegisterBankInfo`, `TargetLowering`, `TargetInstrInfo`, LLVM constant/APInt/APFloat utilities, size-optimization helpers.
- Integration role: this is the shared toolbox used across most GlobalISel passes; many seemingly unrelated transforms depend on these helpers for legality-safe constant folding and MIR structural queries.
- Risks: many analyses assume SSA and only look through a small opcode set; undef/poison reasoning is conservative and recursion-bounded; vector/type helpers explicitly reject fixed/scalable mixes in some cases; dead-instruction erasure and lost-debug-location tracking require callers to use observer/checkpoint patterns correctly.
- Study notes: the constant-lookthrough template near the middle is a hotspot utility used everywhere; for behavior questions, separate “query helpers” from “mutating helpers” because this file mixes both policy-free utilities and transformation-sensitive routines.
