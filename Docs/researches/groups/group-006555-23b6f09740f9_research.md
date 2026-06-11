## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCLoopInstrFormPrep.cpp`
- Purpose: `FunctionPass` that rewrites innermost loop memory-address recurrences so later PPC instruction selection can use preferred addressing forms: update/pre-inc, DS (4-byte aligned displacement), DQ (16-byte aligned displacement), plus optional “chain commoning” to reuse offsets and reduce pointer-register pressure.
- Important symbols:
  - Hidden tuning flags: `ppc-formprep-max-vars`, per-form limits (`ppc-preinc-prep-max-vars`, `ppc-dsprep-max-vars`, `ppc-dqprep-max-vars`), `ppc-formprep-prefer-update`, `ppc-formprep-update-nonconst-inc`, `ppc-formprep-chain-commoning`, and minimum profitability thresholds.
  - Data model: `BucketElement` and `Bucket` group loop memory ops by common `SCEVAddRecExpr` base/step.
  - Core methods: `collectCandidates`, `updateFormPrep`, `dispFormPrep`, `chainCommoning`, `rewriteForBase`, `rewriteForBucketElement`, `alreadyPrepared`, `getNodeForInc`.
- Dependencies:
  - Heavy on `LoopInfo`, `ScalarEvolution`, `SCEVExpander`, CFG utilities, `BasicBlockUtils`, `LoopUtils`, and optional `DominatorTree`.
  - Integrates with PPC subtarget feature checks (`hasAltivec`, `hasP9Vector`) and PPC intrinsics (`prefetch`, `ppc_vsx_lxvp/stxvp`).
- Integration role: runs per function, walks loop nest depth-first, inserts preheaders if needed, rewrites pointer PHIs/GEPs before backend lowering so later ISel/LSR can emit more profitable PowerPC memory forms.
- Risks:
  - Profitability is heuristic and option-gated; comments note several base-selection/commoning cases are intentionally incomplete.
  - Rewrites do `replaceAllUsesWith` on pointer values and then delete dead instructions/PHIs; correctness depends on SCEV matching, loop shape (`getLoopPredecessor`, latch), and safe expansion.
  - `alreadyPrepared` only recognizes some existing PHI shapes; missed matches can duplicate prep.
- Study notes:
  - Candidate collection first filters on pointer address space 0, loop-variant pointers, and affine add recurrences.
  - DS/DQ prep chooses a base by remainder bucket modulo 4/16.
  - Update-form prep prefers non-prefetch members as the chosen base.
  - Chain commoning is explicitly “manual-unroll shaped” and not a general optimizer.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCLowerMASSVEntries.cpp`
- Purpose: `ModulePass` that rewrites generic MASSV vector-library declarations/calls into subtarget-specific PowerPC entry points, e.g. generic MASSV names to `*_P8`, `*_P9`, or `*_P10`.
- Important symbols:
  - `MASSVFuncs[]` is auto-populated from `VecFuncs.def`.
  - `getCPUSuffix` maps `PPCSubtarget` capability/AIX ABI to suffix strings.
  - `handlePowSpecialCases` rewrites `__powf4`/`__powd2` calls with exponents `0.25` or `0.75` to `llvm.pow` intrinsics when fast-math flags permit.
  - `lowerMASSVCall` updates callsites via `Module::getOrInsertFunction`.
- Dependencies:
  - Requires `TargetTransformInfoWrapperPass`; fetches `PPCTargetMachine` via `TargetPassConfig`.
  - Uses per-caller-function subtarget lookup, so the same module may get different lowered names at different callsites if subtargets differ.
- Integration role: library-call canonicalization before later optimization/codegen, ensuring vector math calls resolve to ABI/subtarget-specific MASSV entries.
- Risks:
  - Only declaration users that are direct `CallInst`s are rewritten.
  - `getCPUSuffix` hard-fails for unsupported minimum subtargets.
  - `lowerMASSVCall` skips dead calls (`use_empty`), so unused decls remain.
- Study notes:
  - The pass changes call targets, not just declarations.
  - Power special-case lowering depends on `hasNoInfs`, `hasApproxFunc`, and for `0.25`, also `hasNoSignedZeros`.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCMCInstLower.cpp`
- Purpose: lowers `MachineInstr`/`MachineOperand` into `MCInst`/`MCOperand` for PPC assembly/object emission.
- Important symbols:
  - `GetSymbolFromOperand` resolves globals and external symbols through `AsmPrinter`/mangler.
  - `GetSymbolRef` applies PPC relocation/specifier logic from `MachineOperand` target flags, TLS model, subtarget PC-relative mode, PIC adjustments, and `ha16/lo16`.
  - Public entry points: `LowerPPCMachineInstrToMCInst` and `LowerPPCMachineOperandToMCOperand`.
- Dependencies:
  - Uses `AsmPrinter`, `MachineFunction`, `PPCFunctionInfo`, `PPCSubtarget`, `TargetMachine`, `MCExpr` builders, and TLS model queries.
  - Consumes many PPCII target flags to choose `PPCMCExpr::Specifier`.
- Integration role: final bridge from machine codegen to MC layer, so relocation correctness, call form, TLS lowering, and assembler syntax all depend on this file.
- Risks:
  - Symbol-ref construction is dense and flag-driven; bad target-flag combinations would silently produce wrong reloc expressions.
  - PC-relative and AIX TLS cases have special branches that are easy to regress.
  - Implicit registers and register masks are intentionally dropped from MC output.
- Study notes:
  - Secure PLT + PIC + BigPIC adds `32768` to PLT references.
  - `MO_PIC_*` forms subtract the function PIC base symbol.
  - DMR row pseudo-registers are remapped to containing `DMR` registers.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCMIPeephole.cpp`
- Purpose: late `MachineFunctionPass` for PPC-specific MI cleanups after SSA-phase transforms and VSX swap removal; it performs both local peepholes and CFG-aware compare/TOC-save simplifications.
- Important symbols/config:
  - Hidden flags: fixed-point reg-reg to reg-imm conversion, sign/zero-extension elimination, conditional trap optimization.
  - Statistics cover TOC saves, ext-elimination, ADDI folding, rotate collapse, EXTSW+SLDI fusion, etc.
  - Core helpers: `simplifyCode`, `UpdateTOCSaves`, `eliminateRedundantTOCSaves`, `eliminateRedundantCompare`, `emitRLDICWhenLoweringJumpTables`, `combineSEXTAndSHL`, `convertUnprimedAccPHIs`.
  - Liveness hygiene: `RegsToUpdate`, `addRegToUpdate`, `addDummyDef`, and explicit `LiveVariables` recomputation are central to safe edits.
- Dependencies:
  - Requires `LiveVariables`, machine dom/postdom trees, block frequency info, `PPCInstrInfo`, `PPCFunctionInfo`, and register-class knowledge.
  - Uses target helpers like `convertToImmediateForm`, `combineRLWINM`, `isTOCSaveMI`, `isSignExtended`, `promoteInstr32To64ForElimEXTSW`.
- Integration role: cleans up selection/scheduling artifacts before RA-adjacent backend stages; also influences prologue behavior via `PPCFunctionInfo::setMustSaveTOC`.
- Risks:
  - Many transforms erase or retarget defs in SSA MI form; kill-flag/liveness maintenance is explicitly fragile.
  - Some optimizations assume unique uses (`hasOneNonDBGUse`) or single-def vregs.
  - Trap optimization deletes all following instructions in a block after unconditional trap insertion.
- Study notes:
  - Patterns include redundant splat/swap cleanup, zero-immediate folding to `r0`, zero-ext load + sign-ext merge, compare-merging across CFG edges, and extsw+shift collapse to `EXTSWSLI`.
  - Partial compare redundancy can move compare instructions into another predecessor and synthesize a CR `PHI`.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCMachineFunctionInfo.cpp`
- Purpose: out-of-line implementation for PowerPC `MachineFunctionInfo` utilities and XCOFF traceback parameter encoding.
- Important symbols:
  - Hidden CLI: `ppc-disable-non-volatile-cr` seeds default per-function policy.
  - Symbol factories: `getPICOffsetSymbol`, `getGlobalEPSymbol`, `getLocalEPSymbol`, `getTOCOffsetSymbol`.
  - ABI metadata helpers: `appendParameterType`, `getParmsType`, `getVecExtParmsType`, `isLiveInSExt`, `isLiveInZExt`.
- Dependencies:
  - Uses `DataLayout`, `MCContext`, `Twine`, and `llvm::XCOFF::TracebackTable` constants.
- Integration role: stores per-function ABI/frame/calling-convention metadata and produces backend-internal symbols used later during emission.
- Risks:
  - Parameter-type bit packing is width-limited to 32 bits and truncates once full.
  - Naming functions depend on `FunctionNumber`; symbol stability follows machine-function numbering, not IR names.
- Study notes:
  - `getParmsType` encoding differs depending on whether vector params exist.
  - `clone` delegates to `cloneInfo<PPCFunctionInfo>` with no custom remap logic.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCMachineFunctionInfo.h`
- Purpose: declares `PPCFunctionInfo`, the PowerPC-specific `MachineFunctionInfo` payload carried through machine codegen.
- Important symbols/state:
  - Frame-slot indices: frame pointer, return address, base pointer, PIC base pointer, ROP hash, CR spill, varargs.
  - Prologue/epilogue and ABI flags: `MustSaveLR`, `MustSaveTOC`, `ShrinkWrapDisabled`, `SpillsCR`, `UsesTOCBasePtr`, `UsesPICBase`, `AIXFuncUseTLSIEForLD`, `AIXFuncTLSModelOptInitDone`.
  - Calling-convention bookkeeping: counts and `ParamtersType` vector, `LiveInAttrs`, `MustSaveCRs`.
  - Public query/update API is mostly simple inline getters/setters.
- Dependencies:
  - `MachineFunctionInfo`, `TargetCallingConv`, `SmallVector`, `ISD::ArgFlagsTy`, `Register`.
- Integration role: central cross-pass storage for PPC frame lowering, ABI emission, TLS model handling, and later peephole/prologue decisions.
- Risks:
  - State is mutable and spread across many passes; correctness depends on passes setting flags consistently.
  - `ParamtersType` name typo is part of API/storage and therefore sticky.
- Study notes:
  - `mustSaveTOC` is later consumed by prologue generation and is set by MI peephole profitability logic.
  - Live-in sign/zero-extension attributes are retained explicitly for later machine optimizations.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCMachineScheduler.cpp`
- Purpose: PowerPC-specific scheduler strategy overrides for both pre-RA (`GenericScheduler`) and post-RA (`PostGenericScheduler`).
- Important symbols/config:
  - Hidden flags: `disable-ppc-sched-addi-load`, `ppc-postra-bias-addi`.
  - Helper `isADDIInstr`.
  - Pre-RA: `biasAddiLoadCandidate` prefers scheduling `ADDI/ADDI8` before loads in same boundary when generic heuristics have not decisively chosen otherwise.
  - Post-RA: `biasAddiCandidate` pushes ADDI earlier to avoid vector-resource stalls.
- Dependencies:
  - Relies on generic scheduler machinery: pressure tracking, latency/resource heuristics, cluster IDs, `SchedBoundary`.
- Integration role: mostly preserves generic scheduler behavior, then injects narrow PPC tie-breakers around address-generation instructions.
- Risks:
  - The PPC heuristic only runs after generic logic leaves `NodeOrder`/`NoCand`; subtle behavior changes depend on that ordering.
  - Reasons are overloaded (`Stall`, `NoCand`) to force preference, which may be non-obvious when debugging schedules.
- Study notes:
  - Pre-RA heuristic is explicitly motivated by hiding latency and anticipating RA-created true dependencies.
  - Post-RA heuristic is about ADDI competing with vector instructions for hardware issue bandwidth.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCMachineScheduler.h`
- Purpose: declarations for PowerPC pre-RA and post-RA scheduler strategy subclasses.
- Important symbols:
  - `PPCPreRASchedStrategy` overrides `tryCandidate`.
  - `PPCPostRASchedStrategy` overrides `initialize`, `pickNode`, `enterMBB`, `leaveMBB`, and `tryCandidate`, plus a PPC-specific `biasAddiCandidate`.
- Dependencies:
  - Thin wrapper over `llvm/CodeGen/MachineScheduler.h`.
- Integration role: header-level hookup point used by target machine scheduling configuration.
- Risks:
  - No data members beyond inherited scheduler state; behavior is entirely in `.cpp`, so interface stability is straightforward.
- Study notes:
  - The overrides show intent to customize both region entry/exit and candidate choice, though most special behavior currently lives only in `tryCandidate`.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCMacroFusion.cpp`
- Purpose: implements PowerPC macro-fusion DAG mutation logic for adjacent instruction pairing during machine scheduling.
- Important symbols:
  - `FusionFeature` models a single fusion rule: support bit, dependent operand index, opcode sets for first/second instructions, and fusion kind enum auto-generated from `.def`.
  - `matchingRegOps`, `matchingImmOps`, `checkOpConstraints`, `shouldScheduleAdjacent`.
  - `createPowerPCMacroFusionDAGMutation()` exports the mutation.
- Dependencies:
  - Pulls feature definitions from `PPCMacroFusion.def` and subtarget feature predicates from `PPCSubtarget`.
  - Uses `createMacroFusionDAGMutation` from generic codegen.
- Integration role: turns declarative opcode-pair specs plus operand constraints into scheduling adjacency preferences, enabling hardware fusion opportunities.
- Risks:
  - Constraint logic is partly hand-coded per fusion kind; bad operand-index assumptions or immediate-sign-extension handling could misclassify pairs.
  - In `shouldScheduleAdjacent`, failing the dependent-register check returns `false` immediately for that feature rather than continuing to other candidate features.
- Study notes:
  - Some fusion kinds require only opcode-class membership; others check exact immediates, CR target register, zero-register exclusions, or SPR numbers for `mtspr` aliases.
  - `FirstMI == nullptr` is used as a cheap “can this be second in a fused pair?” probe.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCMacroFusion.def`
- Purpose: declarative table of PowerPC macro-fusion opcode pairs and associated subtarget feature gates.
- Important symbols/config:
  - `FUSION_FEATURE(TYPE, HAS_FEATURE, DEP_OP_IDX, OPSET1, OPSET2)` entries describe first-op set, second-op set, and optional data-dependency operand index.
  - Includes fusion families such as `AddiLoad`, `AddisLoad`, arithmetic/logical pairs, SHA3 rotate+xor, load+compare, wide-immediate construction, and zero-move branch pairs.
  - Appends `PPCBack2BackFusion.def`, so this file is an aggregation point.
- Dependencies:
  - Consumed by `PPCMacroFusion.cpp` with different macro definitions to build enums and feature tables.
- Integration role: central declarative source for scheduling fusion policy; backend behavior changes significantly by editing this file.
- Risks:
  - Comments encode semantic constraints not expressible in the macro arguments; those must stay synchronized with `checkOpConstraints`.
  - No include guard by design.
- Study notes:
  - `DEP_OP_IDX` convention assumes the producer def is operand 0 of the first instruction.
  - Several entries rely on alias opcodes (`MTSPR`, `RLDICR`, etc.) rather than only canonical mnemonics.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCMacroFusion.h`
- Purpose: declares the PowerPC macro-fusion DAG mutation factory.
- Important symbols:
  - `createPowerPCMacroFusionDAGMutation()`.
- Dependencies:
  - Only `MachineScheduler.h`.
- Integration role: target machine adds this mutation to the machine scheduler to activate the fusion rules implemented in `.cpp`.
- Risks:
  - Minimal; behavior is entirely elsewhere.
- Study notes:
  - File comment explicitly documents the required target-machine hookup.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCOperands.td`
- Purpose: TableGen definitions for PowerPC operand classes, especially immediates, relocatable immediates, branch targets, CR masks, displacement forms, TLS operands, and parser/encoder/decoder bindings.
- Important symbols/config:
  - Reusable operand base classes: `ImmediateAsmOperand`, `ImmediateOp`, `UImmediateOp`, `ImmediateRelocOp`, `UImmediateRelocOp`.
  - Multiclasses generate full operand families plus DAG pattern leaves: `SignedImmediate`, `UnsignedImmediate`, `SignedImmediateReloc`, `SignedImmediateWithPCRel`, etc.
  - Immediate transform: `NEG_S32`.
  - Concrete operand families: `u1imm`..`u32imm`, `s5imm`, `s16imm`, `s17imm`, `s32imm`, `s34imm`, 64-bit variants, `neg_s32imm`, `immZero`, `atimm`.
  - Addressing/displacement operands: `dispRI`, `dispRIX`, `dispRIX16`, `dispRI34`, `dispRI34_pcrel`, SPE forms, TLS/call forms.
- Dependencies:
  - Binds to parser predicate methods, print/decoder/encoder methods implemented elsewhere in the PPC backend.
  - Uses fixup names like `PPC::fixup_ppc_half16`, `fixup_ppc_pcrel32`, `fixup_ppc_imm34`.
- Integration role: foundational operand schema for instruction definitions, asm parsing/printing, MC encoding, and SelectionDAG immediate matching.
- Risks:
  - Many “special case” operands intentionally diverge between parse/print width and semantic width (`s17imm`, `u8imm_trunc`, `immZero`), so misuse in instruction defs could cause encoding/assembly mismatches.
  - PC-relative vs non-PC-relative variants are split at operand-definition level, so instruction defs must pick the correct one.
- Study notes:
  - `s17imm` exists mainly for GNU assembler compatibility on `addis/lis`.
  - `immZero` is explicitly assembly/MC-only and not meant for DAG pattern matching.
  - Comments clearly separate operand schema from actual instruction semantics, useful when tracing backend encoding bugs.
