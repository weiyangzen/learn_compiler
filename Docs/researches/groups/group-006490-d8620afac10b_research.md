## `sources/llvm-project/llvm/lib/Target/ARM/MVETPAndVPTOptimisationsPass.cpp`
Purpose: pre-regalloc `MachineFunctionPass` for ARM MVE that rewrites low-overhead loop pseudos and MVE predicate flows so later passes, especially low-overhead loop lowering and VPT block insertion, see simpler and more legal machine IR.

Important symbols/configuration:
- Hidden flags `arm-enable-merge-loopenddec` and `arm-set-lr-predicate` gate major transforms.
- `MVETPAndVPTOptimisations::runOnMachineFunction` requires/preserves `MachineLoopInfo` and `MachineDominatorTree`.
- `findLoopComponents` reconstructs the loop pseudo chain: start, PHI, dec, end.
- Loop transforms: `LowerWhileLoopStart`, `MergeLoopEnd`, `ConvertTailPredLoop`.
- Predicate/VCCR transforms: `ReplaceVCMPsByVPNOTs`, `ReplaceConstByVPNOTs`, `ReduceOldVCCRValueUses`, `ConvertVPSEL`, `HintDoLoopStartReg`.

Dependencies:
- ARM target helpers from `MVETailPredUtils.h`, `Thumb2InstrInfo.h`, `ARMSubtarget.h`, and machine analyses like `MachineRegisterInfo`, dominators, loops.
- Uses MVE-specific predicate helpers such as `findFirstVPTPredOperandIdx`, `getVPTInstrPredicate`, `isVCTP`, and ARM opcodes/predication enums.

Integration role:
- Bridges generic loop pseudos and final ARM/MVE encodings.
- Normalizes while-loop setup into `t2WhileLoopStartLR`, merges `t2LoopDec` + `t2LoopEnd` into `t2LoopEndDec`, upgrades low-overhead loops to tail-predicated variants, and reduces VCCR lifetime pressure before register allocation.
- Prepares `MVEVPTBlockPass` by making larger, cleaner VPT-compatible predicate regions.

Risks:
- Many transforms assume strict loop shapes, exact PHI arity/order, and COPY-only def-use chains; unusual MIR can cause early bailouts.
- Reversion paths are safety-critical: illegal LR users, calls, or extra copies revert low-overhead constructs back to explicit cmp/branch/sub sequences.
- VCCR/VPNOT rewrites depend on kill-flag maintenance and dominance; mistakes here can silently corrupt predicate semantics.
- `ConvertVPSEL` is explicitly a semantic approximation for tail-predicated cases.

Study notes:
- Read in two passes: low-overhead loop legalization first, then VCCR/VPT optimization patterns.
- The central invariant is “preserve semantics while reducing pressure on LR/VPR/VCCR and making later backend passes pattern-matchable.”

## `sources/llvm-project/llvm/lib/Target/ARM/MVETailPredUtils.h`
Purpose: shared inline utilities for ARM low-overhead and tail-predicated loop pseudos, used by multiple ARM backend passes.

Important symbols/configuration:
- Opcode classification/mapping helpers: `VCTPOpcodeToLSTP`, `getTailPredVectorWidth`, `isVCTP`, `isDoLoopStart`, `isWhileLoopStart`, `isLoopStart`.
- Structural helper `getWhileLoopStartTargetBB`.
- Reversion helpers: `RevertWhileLoopStartLR`, `RevertDoLoopStart`, `RevertLoopDec`, `RevertLoopEnd`.

Dependencies:
- Depends on ARM opcode enums and generic machine-instr builders/operands.
- Assumes callers provide `TargetInstrInfo` and correct pseudo opcode kinds.

Integration role:
- Encapsulates pseudo-to-explicit-instruction fallback logic.
- Lets optimization/legalization passes switch between compact low-overhead loop forms and ordinary Thumb2 cmp/sub/branch sequences without duplicating builder code.

Risks:
- Mostly assertion-guarded; passing the wrong pseudo kind is programmer error.
- Reversion routines encode exact operand positions, so operand layout changes in TableGen/pseudos would require synchronized updates here.

Study notes:
- This header is the contract layer for “undoing” low-overhead loop pseudos.
- The helpers clarify the semantic model: while-loop starts hold exit targets, loop-end pseudos imply decrement/compare/branch behavior.

## `sources/llvm-project/llvm/lib/Target/ARM/MVETailPredication.cpp`
Purpose: IR-level `LoopPass` that replaces `llvm.get.active.lane.mask` patterns in vectorized loops with ARM MVE `VCTP` intrinsics so later backend passes can generate DLSTP/WLSTP/LETP-style tail-predicated loops.

Important symbols/configuration:
- Global option `tail-predication` with enabled/disabled/forced modes, including reduction-policy variants.
- `MVETailPredication::runOnLoop` requires `ScalarEvolution`, `LoopInfo`, `TargetPassConfig`, and `TargetTransformInfo`.
- Core logic: `TryConvertActiveLaneMask`, `IsSafeActiveMask`, `InsertVCTPIntrinsic`.

Dependencies:
- Relies heavily on `ScalarEvolution`/`SCEVAddRecExpr` reasoning, loop preheaders, hardware-loop setup intrinsics (`start_loop_iterations`, `test_start_loop_iterations`), and ARM subtarget feature checks (`hasMVEIntegerOps`, `hasV8_1MMainlineOps`).
- Uses `SCEVExpander` to materialize the start count.

Integration role:
- This is the IR-front half of ARM tail predication. It converts vectorizer-emitted active-lane-mask idioms into ARM-specific intrinsics, leaving final machine lowering to later ARM backend passes.
- Builds a `Processed` PHI in the loop header and rewrites mask users to `arm_mve_vctp{8,16,32,64}` intrinsics.

Risks:
- Safety is conservative unless forced: exact vector width, induction step, loop membership, overflow/non-negativity, and start alignment must all match expected forms.
- Any mismatch between hardware-loop trip count and active-lane-mask element count blocks transformation.
- Forced modes can bypass overflow proof, which the comments mark as potentially unsafe.

Study notes:
- The key proof is that the loop’s vector-trip formulation matches `ceil(ElemCount / VF)`.
- The pass is best understood as pattern recognition on vectorized hardware-loop IR, not as a general predication optimizer.

## `sources/llvm-project/llvm/lib/Target/ARM/MVEVPTBlockPass.cpp`
Purpose: post-regalloc `MachineFunctionPass` that inserts concrete MVE VPT/VPST block instructions around already-predicated MVE instructions.

Important symbols/configuration:
- Requires `NoVRegs`, so it runs after register allocation.
- Main entry: `InsertVPTBlocks`.
- Helpers:
  - `findVCMPToFoldIntoVPST` finds a preceding VCMP that can become a VPT-form compare.
  - `StepOverPredicatedInstrs` scans candidate predicated runs.
  - `CreateVPTBlock` maximizes VPT block size, including VPNOT removal/Then-Else expansion.
  - `IsVPRDefinedOrKilledByBlock` protects VPNOT elimination legality.

Dependencies:
- Uses `Thumb2InstrInfo`, `TargetRegisterInfo`, ARM VPT predicate helpers, bundle utilities, and MVE opcode mappings like `VCMPOpcodeToVPT`.

Integration role:
- Finalizes MVE predication structure into bundled VPT regions once physical registers exist.
- Opportunistically folds VCMP into the VPT header and removes certain VPNOT instructions to enlarge 4-instruction VPT blocks.

Risks:
- The pass assumes input predicates are `Then`/`None`; `Else` at entry is asserted as unexpected.
- VPNOT removal is only allowed when later instructions define/kill `VPR`; otherwise semantics could change.
- Folding a VCMP requires no intervening redefinitions of compare operands.

Study notes:
- This file is the machine-level analogue of Thumb IT block formation, but for MVE vector predication.
- The interesting optimization is not just insertion; it is VPT block growth by absorbing VPNOT-separated else-path instructions.

## `sources/llvm-project/llvm/lib/Target/ARM/TargetInfo/ARMTargetInfo.cpp`
Purpose: target-registration glue for ARM/Thumb target identities.

Important symbols/configuration:
- Singleton target accessors: `getTheARMLETarget`, `getTheARMBETarget`, `getTheThumbLETarget`, `getTheThumbBETarget`.
- `LLVMInitializeARMTargetInfo()` registers four triples with `TargetRegistry`.

Dependencies:
- Uses `TargetRegistry`, `Triple`, and LLVM ABI/export visibility macros.

Integration role:
- Supplies the target-info entrypoints used by LLVM target discovery/loading.
- Distinguishes ARM vs Thumb and little- vs big-endian variants, all under backend name `"ARM"`.

Risks:
- Very low complexity; the main maintenance risk is mismatch between registered triples/names and the rest of target initialization.

Study notes:
- This is one layer of LLVM’s multi-stage target initialization; it only registers `Target` objects, not MC/codegen pieces.

## `sources/llvm-project/llvm/lib/Target/ARM/TargetInfo/ARMTargetInfo.h`
Purpose: declarations for ARM target singleton accessors.

Important symbols/configuration:
- Declares `Target` forward reference and four accessors for ARM/Thumb LE/BE targets.

Dependencies:
- Minimal header-only dependency footprint.

Integration role:
- Shared interface consumed by target registration/init code.

Risks:
- Essentially none beyond keeping declarations synchronized with the `.cpp`.

Study notes:
- This header is intentionally narrow to avoid pulling larger target headers into basic target-info users.

## `sources/llvm-project/llvm/lib/Target/ARM/TargetInfo/CMakeLists.txt`
Purpose: build definition for the ARM target-info component library.

Important symbols/configuration:
- Defines `LLVMARMInfo` from `ARMTargetInfo.cpp`.
- Links against `MC` and `Support`.
- Adds the library to component `ARM`.

Dependencies:
- CMake-level dependency on LLVM component infrastructure.

Integration role:
- Separates lightweight target-info registration from heavier codegen libraries, matching LLVM’s componentized build structure.

Risks:
- Misconfigured link/component declarations would break target discovery or library composition.

Study notes:
- Useful for understanding which target pieces are available in minimal builds: this component is intentionally small.

## `sources/llvm-project/llvm/lib/Target/ARM/Thumb1FrameLowering.cpp`
Purpose: Thumb1-specific frame lowering implementation for prologue/epilogue emission, call-frame elimination, and callee-saved spill/restore strategy.

Important symbols/configuration:
- Entry points: `emitPrologue`, `emitEpilogue`, `eliminateCallFramePseudoInstr`, `spillCalleeSavedRegisters`, `restoreCalleeSavedRegisters`.
- Stack adjustment helpers: `emitPrologueEpilogueSPUpdate`, `emitCallSPUpdate`.
- Thumb1-specific LR restore path: `needPopSpecialFixUp`, `emitPopSpecialFixUp`.
- Register-order utilities and split push/pop helpers for low vs high GPRs.

Dependencies:
- Uses `ARMFrameLowering`, `Thumb1InstrInfo`, `ThumbRegisterInfo`, `ARMFunctionInfo`, CFI builders, live-reg analysis, and ARM register classes.
- Depends on Thumb1 encoding constraints: low-register-only push/pop forms, no direct high-register memory ops, limited SP immediates, special LR handling.

Integration role:
- Converts abstract stack-frame decisions into legal Thumb1 machine sequences.
- Handles frame records, split push/pop of high registers via temporary low registers, stack realignment, base-pointer setup, and unwind CFI.
- Cooperates closely with `ThumbRegisterInfo` and `Thumb1InstrInfo` for large stack adjustments and legal temporary sequences.

Risks:
- The file is dense with ABI- and encoding-sensitive control flow; bugs here affect unwind info, return sequences, varargs, CMSE/v5T behavior, and correctness of saved LR/FP state.
- Thumb1 limitations force multi-step restore logic; temporary-register selection and live-in LR restoration are especially subtle.
- Many paths depend on `MachineInstr::FrameSetup/FrameDestroy` markers being intact.

Study notes:
- Read around the split between low-register and high-register save areas first; that explains much of the prologue/epilogue complexity.
- The “special pop fixup” exists because Thumb1 cannot generally pop directly into `LR` while also doing required SP adjustment.

## `sources/llvm-project/llvm/lib/Target/ARM/Thumb1FrameLowering.h`
Purpose: Thumb1 frame-lowering class declaration.

Important symbols/configuration:
- Declares overrides for prologue/epilogue emission, callee-save spill/restore, call-frame elimination, reserved-call-frame policy, and epilogue suitability.
- Disables shrink wrapping via `enableShrinkWrapping` returning `false`.
- Declares private LR-fixup helpers.

Dependencies:
- Extends `ARMFrameLowering`; depends on machine-function/frame-lowering interfaces.

Integration role:
- Defines Thumb1’s specialized frame-lowering surface used by PEI and related backend passes.

Risks:
- The header documents a key architectural constraint: Thumb1 epilogues may require synthesized POP/ADD/BX sequences instead of direct LR restoration.

Study notes:
- The comments summarize the core ABI problem more clearly than the implementation: no normal Thumb1 POP-to-LR plus post-pop SP adjustment combination.

## `sources/llvm-project/llvm/lib/Target/ARM/Thumb1InstrInfo.cpp`
Purpose: Thumb1 `TargetInstrInfo` implementation covering copies, stack slot loads/stores, stack-guard expansion, and a scheduling hook.

Important symbols/configuration:
- `getNop` uses `tMOVr r8, r8`.
- `copyPhysReg` chooses among `tMOVr`, `tMOVSr`, temp-register shuttling, or push/pop fallback depending on architecture level and available registers/CPSR.
- `storeRegToStackSlot` / `loadRegFromStackSlot` emit `tSTRspi` / `tLDRspi`.
- `expandLoadStackGuard` selects execute-only / DSO-local / literal-load forms.
- `canCopyGluedNodeDuringSchedule` allows cloning `tADCS`/`tSBCS` despite glue.

Dependencies:
- Uses `ARMSubtarget`, `LiveRegUnits`, frame info, stack protector metadata, and ARM opcode/register-class knowledge.

Integration role:
- Provides Thumb1-legal instruction selection for generic backend services like spills and register copies.
- Hides Thumb1 encoding gaps behind multi-instruction fallbacks.

Risks:
- `copyPhysReg` is correctness-sensitive because Thumb1 low-register copies are restricted and CPSR clobbering matters on pre-v6.
- Stack-guard expansion path selection depends on code model details like execute-only and DSO locality.

Study notes:
- The push/pop fallback in `copyPhysReg` is a good example of LLVM preferring correctness over elegance when encoding space is limited.
- This file complements, rather than replaces, common ARM instruction info in the base class.

## `sources/llvm-project/llvm/lib/Target/ARM/Thumb1InstrInfo.h`
Purpose: Thumb1 instruction-info class declaration.

Important symbols/configuration:
- Declares overrides for NOP selection, unindexed opcode query, physical register copy, stack slot load/store, and glued-node scheduling behavior.
- Holds a `ThumbRegisterInfo RI` member and exposes it via `getRegisterInfo()`.

Dependencies:
- Extends `ARMBaseInstrInfo`; includes `ThumbRegisterInfo.h`.

Integration role:
- Binds Thumb1 instruction semantics and register-info access into one target-instr-info object.

Risks:
- Minimal; mainly interface synchronization with the implementation.

Study notes:
- The private `expandLoadStackGuard` override shows stack protector lowering is target-instr-info-driven.

## `sources/llvm-project/llvm/lib/Target/ARM/Thumb2ITBlockPass.cpp`
Purpose: post-regalloc `MachineFunctionPass` that inserts Thumb-2 `IT` instructions and bundles following predicated instructions into legal IT blocks.

Important symbols/configuration:
- Requires `NoVRegs`.
- Tracks statistics `NumITs` and `NumMovedInsts`.
- Core methods: `InsertITInstructions` and `MoveCopyOutOfITBlock`.
- Utility helpers: `TrackDefUses`, `ClearKillFlags`, `isCopy`.

Dependencies:
- Uses `Thumb2InstrInfo`, `ARMFunctionInfo`, `TargetRegisterInfo`, instruction bundles, and ARM predicate helpers (`getITInstrPredicate`).

Integration role:
- Converts per-instruction condition codes in machine IR into actual Thumb2 IT encoding structure.
- Optionally moves plain copies ahead of the IT instruction to merge adjacent conditional ops into a larger block, while respecting def/use hazards and CPSR behavior.
- Sets `AFI->setHasITBlocks(true)` so later code understands IT presence.

Risks:
- IT block formation is limited by branch/return placement, register hazards, and `-arm-restrict-it`.
- Moving copies is intentionally conservative; mishandling CPSR-defining copies or kill flags would break semantics.
- The pass assumes predicated branch instructions are not IT-block members and normalizes them via `getITInstrPredicate`.

Study notes:
- This is the Thumb scalar analogue of `MVEVPTBlockPass`.
- The bundling step matters because later passes/schedulers treat IT blocks structurally.

## `sources/llvm-project/llvm/lib/Target/ARM/Thumb2InstrInfo.cpp`
Purpose: Thumb2 `TargetInstrInfo` implementation plus shared Thumb2 helper functions for predicates, VPT predicates, frame-index rewriting, and large immediate materialization.

Important symbols/configuration:
- Hidden knobs: `old-thumb2-ifcvt`, `prefer-no-csel`.
- Core methods: `ReplaceTailWithBranchTo`, `isLegalToSplitMBBAt`, `optimizeSelect`, `copyPhysReg`, stack slot load/store, `expandLoadStackGuard`, `commuteInstructionImpl`, `isSchedulingBoundary`.
- Free helpers:
  - `emitT2RegPlusImmediate`
  - `rewriteT2FrameIndex`
  - `getITInstrPredicate`
  - `findFirstVPTPredOperandIdx`, `findVPTInactiveOperandIdx`, `getVPTInstrPredicate`
  - `recomputeVPTBlockMask`

Dependencies:
- Depends on `ARMBaseInstrInfo`, `ARMFunctionInfo`, `ARMSubtarget`, addressing-mode helpers, and MVE VPT predicate layout conventions.

Integration role:
- Central Thumb2 backend utility layer used by many passes.
- Handles Thumb2-specific branch-tail replacement with IT mask repair, CSEL fallback for select optimization on v8.1-M, legal frame-index rewriting across many addressing modes, and VPT predicate introspection/rewrite support for MVE passes.

Risks:
- `rewriteT2FrameIndex` is particularly complex: many address modes, SP/non-SP opcode variants, scaled immediates, sign handling, and register-class constraints.
- `recomputeVPTBlockMask` assumes the surrounding predicated block structure remains well-formed.
- `optimizeSelect` introduces `t2CSEL` only for virtual destinations and under subtarget/option constraints.

Study notes:
- This file is both an instruction-info implementation and a utility hub for Thumb2/MVE predicate mechanics.
- The VPT helper APIs defined here are foundational for the MVE passes in this work item.

## `sources/llvm-project/llvm/lib/Target/ARM/Thumb2InstrInfo.h`
Purpose: declaration surface for Thumb2 instruction-info behavior and Thumb2/MVE predicate helper APIs.

Important symbols/configuration:
- Declares overrides for branch-tail replacement, MBB splitting legality, copy/load/store, select optimization, commuting, and scheduling boundaries.
- Exposes `getITInstrPredicate`, VPT predicate helpers, inactive-lane operand lookup, and `recomputeVPTBlockMask`.

Dependencies:
- Extends `ARMBaseInstrInfo`; includes `ThumbRegisterInfo.h`.

Integration role:
- Shared contract for Thumb2 backend code and MVE passes needing instruction-level predicate metadata.

Risks:
- The free-function API here couples clients to operand-layout conventions of TableGen-emitted instructions.

Study notes:
- The header marks an important design split: Thumb scalar predicates use IT helpers, MVE vector predicates use VPT helpers.

## `sources/llvm-project/llvm/lib/Target/ARM/Thumb2SizeReduction.cpp`
Purpose: machine pass that shrinks eligible 32-bit Thumb2 instructions to 16-bit Thumb encodings for size, with CPSR- and hazard-aware legality checks.

Important symbols/configuration:
- Statistics: `NumNarrows`, `Num2Addrs`, `NumLdSts`.
- Hidden limits: `t2-reduce-limit`, `t2-reduce-limit2`, `t2-reduce-limit3`.
- `ReduceTable` drives opcode mapping, immediate limits, low-register constraints, predication/CPSR semantics, partial-flag behavior, and special-case handling.
- Main logic: `ReduceMBB`, `ReduceMI`, `ReduceTo2Addr`, `ReduceToNarrow`, `ReduceLoadStore`, `ReduceSpecial`, `VerifyPredAndCC`, `canAddPseudoFlagDep`.

Dependencies:
- Uses `Thumb2InstrInfo`, `ARMSubtarget`, postorder traversal, MC asm info, machine bundles, and function size-optimization flags.
- Maintains per-block CPSR-latency state through `BlockInfo`.

Integration role:
- Late machine-code size optimizer for Thumb2, respecting instruction predicates, IT blocks, flag liveness, prologue/epilogue constraints, and target quirks.
- Can also rewrite certain load/store multiple or post-indexed forms into smaller Thumb1-style encodings when semantics permit.

Risks:
- Table-driven but semantically dense: predication, optional CPSR defs, low-register-only forms, and writeback subtleties all interact.
- The partial-CPSR update avoidance heuristic is performance-sensitive, not just correctness-sensitive.
- Prologue/epilogue shrinking is suppressed when Windows CFI unwind requirements could be disturbed.

Study notes:
- `ReduceTable` is the key artifact; most pass behavior is encoded there.
- The pass is not purely size-driven; it deliberately avoids some shrinkings that would introduce harmful flag dependencies.

## `sources/llvm-project/llvm/lib/Target/ARM/ThumbRegisterInfo.cpp`
Purpose: Thumb register-info implementation, mostly Thumb1-specific frame-index elimination and immediate materialization support, with shared constant-pool loaders for Thumb1/Thumb2.

Important symbols/configuration:
- `ThumbRegisterInfo` tracks `IsThumb1Only`.
- Register-class policy: `getLargestLegalSuperClass`, `getPointerRegClass`.
- Constant materialization helpers: `emitThumb1LoadConstPool`, `emitThumb2LoadConstPool`, `emitLoadConstPool`.
- Address materialization helpers: `emitThumbRegPlusImmInReg`, `emitThumbRegPlusImmediate`.
- Frame-index logic: `rewriteFrameIndex`, `resolveFrameIndex`, `eliminateFrameIndex`, `useFPForScavengingIndex`.

Dependencies:
- Uses `ARMBaseRegisterInfo`, `ARMSubtarget`, frame lowering, constant pools, scavenging, and machine function/frame metadata.

Integration role:
- Supplies the Thumb-specific register/legalization machinery that frame lowering and generic PEI rely on.
- For Thumb1 especially, it rewrites frame-index references into legal low-register/SP-relative forms or synthesizes address-computation sequences.

Risks:
- Thumb1 frame-index elimination is highly encoding-sensitive: high-register bases, execute-only mode, scavenging slots, predicate stripping/reinsertion, and large offsets all interact.
- Incorrect offset splitting or opcode conversion (`tLDRspi` -> `tLDRi`, etc.) would break stack access correctness.

Study notes:
- This file is where many Thumb1 “can’t encode that directly” issues are resolved.
- The distinction between `emitThumbRegPlusImmInReg` and `emitThumbRegPlusImmediate` is useful: one materializes via register, the other prefers short add/sub sequences first.

## `sources/llvm-project/llvm/lib/Target/ARM/ThumbRegisterInfo.h`
Purpose: declaration of Thumb register-info behavior, especially Thumb1-specific frame-index handling.

Important symbols/configuration:
- Declares overrides for register-class queries, constant-pool loads, frame-index resolution/elimination, and scavenging-slot placement policy.
- Exposes `rewriteFrameIndex` as an internal helper for Thumb1 lowering paths.

Dependencies:
- Extends `ARMBaseRegisterInfo`.

Integration role:
- Defines the interface used by frame lowering, PEI, and stack-slot resolution code for Thumb targets.

Risks:
- Mostly interface-level; the key design point is that Thumb1 diverges from ARMBase behavior for frame-index handling.

Study notes:
- The header comment accurately captures the implementation split: Thumb2 mostly follows the base class, Thumb1 overrides the difficult pieces.

## `sources/llvm-project/llvm/lib/Target/ARM/Utils/ARMBaseInfo.cpp`
Purpose: small utility implementation file for ARM encoding/assembly metadata, especially predicate block-mask growth and system-register lookup wrappers.

Important symbols/configuration:
- `expandPredBlockMask` grows a VPT/IT-style block mask with a `Then` or `Else` step.
- `ARMSysReg` lookup wrappers provide M-class system-register queries by encoding or APSR qualifier form.
- Includes generated tables from `ARMGenSystemRegister.inc`.
- `ARMBankedReg` namespace exposes generated banked-register lists.

Dependencies:
- Depends on `ARMBaseInfo.h` and generated system-register metadata.

Integration role:
- `expandPredBlockMask` is used by MVE VPT logic to build or recompute block masks.
- System-register wrappers provide backend/asm support code with stable lookup entrypoints around generated data.

Risks:
- `expandPredBlockMask` assumes masks are not already full and panics on unknown states.
- Generated-table interfaces mean encoding/layout changes in `.inc` generation must stay aligned with these wrappers.

Study notes:
- Even though small, this file is directly relevant to VPT block construction in this subset.
- The mask-expansion function encodes the exact finite-state progression of ARM predicate block masks.
