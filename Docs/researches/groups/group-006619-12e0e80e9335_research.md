## `sources/llvm-project/llvm/lib/Target/X86/X86ISelLowering.h`
- Purpose: main X86 `TargetLowering` interface for SelectionDAG lowering. It declares X86-specific legality, custom lowering, calling-convention, memory-access, atomic, tail-call, inline-asm, stack-protector, and vector/mask handling hooks.
- Important symbols/config:
  - `X86::RoundingMode` and `getRoundingModeX86` expose x87/MXCSR rounding-mode mapping.
  - Free helpers such as `mayFoldLoad`, `mayFoldIntoStore`, `isCalleePop`, `isExtendedSwiftAsyncFrameSupported`, `isConstantSplat` drive target-specific combines and ABI decisions.
  - `X86TargetLowering` contains dense override surface: `LowerOperation`, `ReplaceNodeResults`, `PerformDAGCombine`, `LowerFormalArguments`, `LowerCall`, `LowerReturn`, memory-access predicates, atomic-expansion choices, and many DAG simplification hooks.
  - Private helpers cluster around call lowering (`LowerCallResult`, `LowerMemArgument`, `EmitTailCallLoadRetAddr`, `ByValNeedsCopyForTailCall`), FP/int conversions, TLS/global address lowering, EH/SjLj, and custom inserters.
  - `X86MaskedGatherScatterSDNode` and subclasses wrap X86 gather/scatter DAG nodes with fixed operand conventions.
- Dependencies: pulls in `TargetLowering`, `MachineFunction`, `X86SelectionDAGInfo`, and forward-declares `X86Subtarget`/`X86TargetMachine`; nearly every decision is subtarget- and ABI-sensitive.
- Integration role: this is the contract between generic LLVM DAG infrastructure and X86-specific lowering code implemented across `.cpp` files, especially call lowering and late DAG/legalization behavior.
- Risks:
  - The interface is very wide; ABI, legalization, and combine behavior are coupled through many small hooks, so subtle subtarget changes can ripple widely.
  - Tail-call and byval support depend on stack layout assumptions encoded in helpers and comments; regressions here tend to be hard to diagnose.
  - Mask/vector special cases (`vXi1`, bf16/f16, x87/SSE interop) are easy places for type/legalization mismatches.
- Study notes: read this as an index. Trace a feature by locating its override here, then its implementation in the corresponding `.cpp`; the call-lowering cluster and mask/vector helpers are the most relevant to the other files in this work item.

## `sources/llvm-project/llvm/lib/Target/X86/X86ISelLoweringCall.cpp`
- Purpose: implements X86 ABI lowering for formal args, calls, returns, varargs, tail calls, stack guards, and several target memory/alignment decisions.
- Important symbols/config:
  - Diagnostics: `errorUnsupported` emits non-fatal backend diagnostics for unsupported ABI/codegen cases.
  - Calling-convention helpers: `shouldDisableRetRegFromCSR`, `shouldDisableArgRegFromCSR`, `handleMaskRegisterForCallingConv`, `hasCalleePopSRet`, `canGuaranteeTCO`, `mayTailCallThisCC`, `shouldGuaranteeTCO`.
  - Mask/vector ABI handling: `lowerMasksToReg`, `lowerRegToMasks`, `Passv64i1ArgInRegs`, `getv64i1Argument`; these are critical for AVX512 `v*i1` passing/returning.
  - Core entry points: `getRegisterTypeForCallingConv`, `getNumRegistersForCallingConv`, `getVectorTypeBreakdownForCallingConv`, `getSetCCResultType`, `getByValTypeAlignment`, `getOptimalMemOpType`, `allowsMemoryAccess`, `LowerFormalArguments`, `LowerCall`, `LowerReturn`, `LowerCallResult`.
  - Varargs support is factored into `VarArgsLoweringHelper`, which creates va_start state, spills live arg regs, and forwards musttail register params.
  - Tail-call machinery: `EmitTailCallLoadRetAddr`, `EmitTailCallStoreRetAddr`, `ByValNeedsCopyForTailCall`, `isEligibleForSiblingCallOpt`, `GetAlignedArgumentStackSize`.
  - Security/runtime integration: `getIRStackGuard`, `insertSSPDeclarations`, `getSafeStackPointerLocation` customize TLS/global stack-protector and SafeStack slots per OS/code model.
- Dependencies: uses `X86CallingConv.h`, frame lowering, machine-function info, jump tables, WinEH, ObjCARC, CFGuard, module flags, and `X86Subtarget` feature predicates extensively.
- Integration role: this is the ABI-heavy implementation behind many declarations in `X86ISelLowering.h`; it bridges IR call semantics to concrete X86 register/stack protocol and feeds later MachineInstr passes with correct CSR masks, callsite metadata, tail-call flags, and frame info.
- Risks:
  - Tail-call legality is complex and spread across ABI compatibility, PIC/GOT behavior, sret semantics, reg masks, stack offsets, and musttail forwarding.
  - 32/64-bit, SysV/Win64, x87/SSE, AVX512-mask, and byval/inalloca/preallocated paths all diverge; cross-product regressions are likely.
  - Several paths recover from unsupported cases by diagnosing and rewriting registers to avoid asserts; correctness depends on later code tolerating that degraded path.
  - `MatchingStackOffset`/copy-elision logic assumes precise frame-object provenance; MIR or lowering changes can silently invalidate sibling-call eligibility.
- Study notes: follow one end-to-end path at a time: formal args, outgoing args, call emission, then result copy-out. The comments around sret, varargs, and tail calls are high-value because they explain why seemingly redundant chain/glue sequencing exists.

## `sources/llvm-project/llvm/lib/Target/X86/X86IndirectBranchTracking.cpp`
- Purpose: machine pass that inserts `ENDBR32`/`ENDBR64` for CET indirect-branch tracking (IBT) at function/block entry points that may be reached indirectly.
- Important symbols/config:
  - Hidden flag `x86-indirect-branch-tracking` can enable the pass explicitly.
  - `addENDBR` inserts an ENDBR only if the target-appropriate opcode is not already present.
  - `needsPrologueENDBR` keys off `doesNoCfCheck`, code model, address-taken status, and linkage.
  - `runIndirectBranchTracking` checks module flag `cf-protection-branch`, JIT+CET state, address-taken MBBs, `returns_twice` callees, and EH landing-pad shapes.
- Dependencies: `X86InstrInfo`, `X86Subtarget`, `X86TargetMachine`, `MachineModuleInfo`, module flags, EH model, and machine basic block metadata like `isMachineBlockAddressTaken()` / `isIRBlockAddressTaken()`.
- Integration role: late MIR hardening pass that prepares machine code for CET-enabled environments; it complements call lowering features like `nocf_check` and CFG-related handling elsewhere.
- Risks:
  - EH handling is model-specific (`SjLj` vs others) and walks label/insertion positions manually; small control-flow layout changes could misplace ENDBR.
  - `returns_twice` handling inserts after a call; correctness depends on preserving intended re-entry points.
  - Module flags and command-line flag interactions determine whether the pass runs; missing flags can silently disable protection.
- Study notes: the pass is structurally simple. The interesting parts are the policy gates (`needsPrologueENDBR`) and special insertion points for EH/`returns_twice`, not the instruction emission itself.

## `sources/llvm-project/llvm/lib/Target/X86/X86IndirectThunks.cpp`
- Purpose: synthesizes thunk functions used to lower indirect calls/jumps into speculation-safe forms: retpolines and LVI control-flow thunks.
- Important symbols/config:
  - Hard-coded thunk name prefixes: `__llvm_retpoline_*` and `__llvm_lvi_thunk_*`.
  - `RetpolineThunkInserter` chooses thunk emission when retpoline indirect calls/branches are enabled and external thunks are not requested.
  - `LVIThunkInserter` emits a single `r11` thunk when LVI control-flow integrity is enabled.
  - `RetpolineThunkInserter::populateThunk` builds the classic speculation trap loop (`pause; lfence; jmp self`) plus a call target block that overwrites the return address with the indirect target register and `ret`s.
  - `LVIThunkInserter::populateThunk` emits `lfence; jmpq *%r11`.
- Dependencies: relies on generic `IndirectThunks`/`ThunkInserterPass` infrastructure, `MachineModuleInfo`, `X86InstrBuilder`, subtarget feature knobs, and explicit machine instruction building.
- Integration role: generated thunks are consumed by earlier/lower layers that rewrite indirect control flow to use them; this is a codegen-time security mitigation pass rather than IR instrumentation.
- Risks:
  - Register choice is ABI/arch-specific: x86-64 only emits `r11`, x86-32 emits several register-specialized thunks including `edi`.
  - Correctness depends on exact CFG/MIR construction details (`addSuccessor`, block-address-taken flags, pre-instr symbol placement); verifier expectations are worked around explicitly.
  - Security properties are microarchitecture-sensitive; comments note Intel/AMD behavior differences motivating `PAUSE` plus `LFENCE`.
- Study notes: compare the two thunk families by emitted control flow. Retpoline is more elaborate because it traps speculation; LVI thunk is a serialization barrier followed by an indirect jump.

## `sources/llvm-project/llvm/lib/Target/X86/X86InsertVZeroUpper.cpp`
- Purpose: inserts `vzeroupper` before calls/returns that may transition from AVX/AVX512 use back into SSE code, avoiding AVX-to-SSE transition penalties.
- Important symbols/config:
  - Hidden flag `x86-use-vzeroupper` controls enablement.
  - `BlockExitState` models per-block AVX upper-lane cleanliness: `PASS_THROUGH`, `EXITS_CLEAN`, `EXITS_DIRTY`.
  - `BlockState` records exit state, dedup state for dirty-successor propagation, and `FirstUnguardedCall`.
  - Helpers: `isYmmOrZmmReg`, `clobbersAllYmmAndZmmRegs`, `hasYmmOrZmmReg`, `callHasRegMask`, `processBasicBlock`, `addDirtySuccessor`.
  - Main algorithm `insertVZeroUpper` does a fast function-level YMM/ZMM usage check, a first pass to classify blocks and local insertions, then a worklist pass to guard calls in successors of dirty blocks.
- Dependencies: post-regalloc MIR (`NoVRegs` required), `MachineRegisterInfo` liveins/physreg liveness, reg masks on calls, subtarget AVX capability and `insertVZEROUPPER()` policy.
- Integration role: a late performance pass after register allocation that reasons about physical YMM/ZMM state across CFG edges and inserts the cleanup instruction only where needed.
- Risks:
  - The analysis assumes `vzeroupper` only matters for Y/ZMM0-15, matching the instruction semantics; AVX512 high registers are intentionally ignored.
  - Calls without reg masks are skipped as special helpers; if such helpers can still trigger transition-sensitive behavior, this pass will miss them.
  - CFG-sensitive propagation is intentionally conservative; it may over-insert or miss opportunities to hoist into predecessors.
- Study notes: the useful mental model is “dirty AVX upper lanes flow through CFG until explicitly cleaned.” The two-phase local-scan plus dirty-successor propagation is the core design.

## `sources/llvm-project/llvm/lib/Target/X86/X86InsertX87Wait.cpp`
- Purpose: strict-FP MIR pass that inserts `WAIT` after x87 instructions when needed to synchronize pending x87 exceptions.
- Important symbols/config:
  - Only active when the function has `Attribute::StrictFP`.
  - `isX87ControlInstruction` filters out x87 control ops that should not get an inserted wait.
  - `isX87NonWaitingControlInstruction` identifies special control instructions that themselves do not perform wait behavior, affecting lookahead logic.
  - `insertWaitInstruction` scans each MBB and inserts `WAIT` after x87 instructions that may raise FP exceptions or touch memory, unless the next x87 instruction already provides the needed synchronization.
- Dependencies: `X86::isX87Instruction`, x87 opcode tables, machine instruction flags like `mayRaiseFPException()` / `mayLoadOrStore()`, and MIR building.
- Integration role: post-isel correctness pass for strict floating-point semantics on x87 code paths; it compensates for x87’s deferred-exception behavior.
- Risks:
  - The decision is opcode- and adjacency-based; if an instruction’s exception/wait behavior is misclassified, strict-FP semantics can drift.
  - It only examines the immediate next instruction in the same block; any more complex scheduling assumptions would need to be preserved by pass ordering.
- Study notes: this file is narrowly scoped and mostly policy-driven. The key thing to learn is which x87 instructions are treated as synchronizing versus non-waiting control operations.
