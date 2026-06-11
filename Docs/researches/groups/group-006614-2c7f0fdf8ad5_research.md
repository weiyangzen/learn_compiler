## `sources/llvm-project/llvm/lib/Target/X86/X86AvoidStoreForwardingBlocks.cpp`
- Machine SSA X86 pass that rewrites memcpy-like XMM/YMM load+store pairs when a preceding smaller store would trigger Intel store-forwarding block penalties; it finds candidate load/store pairs, scans nearby predecessors for blocking stores, and rebuilds the copy as smaller scalar/XMM chunks.
- Core pieces are `X86AvoidSFBImpl`, `findPotentiallylBlockedCopies`, `findPotentialBlockers`, `breakBlockedCopies`, `buildCopies`, and `buildCopy`; gating comes from `-x86-disable-avoid-SFB`, `-x86-sfb-inspection-limit`, 64-bit mode, simple addressing-mode checks, `MachineMemOperand` alias queries, and SSA `MachineRegisterInfo`.
- Study notes and risks: scope is intentionally narrow (same-MBB memcpy pair, one memoperand, base+disp addresses, first-order predecessors only); the pass mutates instructions but never sets `Changed = true`, so the return value looks wrong; the final `buildCopies` call passes `LMMOffset` for both load/store MMO offsets, unlike earlier calls, which is worth verifying.

## `sources/llvm-project/llvm/lib/Target/X86/X86AvoidTrailingCall.cpp`
- Win64-specific post-RA cleanup pass that inserts `INT3` after trailing calls or into trailing empty blocks so the Windows unwinder never decodes into the next function/funclet and so terminal regular blocks are non-empty.
- Main logic is `UpdatedOnX86AvoidTrailingCallPass`; it only runs meaningfully when `MF.hasWinCFI()`, inspects blocks that end a function or precede EH funclet entries, treats only non-meta/non-pseudo instructions as “real”, and preserves CFG analyses in the new-PM path.
- Risks and study notes: deliberately conservative around pseudos because some expand to nothing; only addresses the documented trailing-call/empty-block invariants, with an explicit `FIXME` about possibly padding before `SEH_Epilogue`.

## `sources/llvm-project/llvm/lib/Target/X86/X86CallFrameOptimization.cpp`
- Pre-regalloc size optimization that turns stack-argument stores in call setup sequences into pushes, shrinking encodings and sometimes reducing register pressure by allowing memory-to-push folding.
- Important pieces are `CallContext`, `isLegal`, `isProfitable`, `collectCallInfo`, `adjustCallSequence`, and `canFoldIntoRegPush`; legality rejects Darwin unwind-encoding hazards, Win64 SP restrictions, unclosed/nested frame setups, and stack-probe-sized call frames, while profitability uses a byte-oriented heuristic around reserved call frames and alignment.
- Study notes and risks: pattern matcher is intentionally strict about contiguous slot writes and SP-relative stores; it updates CFI per push when frame-pointer-less; folding is very conservative, so many valid cases are left on the table by design.

## `sources/llvm-project/llvm/lib/Target/X86/X86CallingConv.cpp`
- C++ support layer for X86 calling conventions that cannot be expressed cleanly in TableGen; it plugs custom allocation rules into the generated `CC_X86` and `RetCC_X86` entrypoints.
- Key helpers cover split `__mmask64` regcall on 32-bit (`CC_X86_32_RegCall_Assign2Regs`), vectorcall SSE/GPR assignment and HVA shadowing, MCU inreg packing, interrupt-ABI stack ordering, pointer widening on x86-64, and special i128/fp128 handling; all operate through `CCState`, `CCValAssign`, `ArgFlags`, and `X86Subtarget`.
- Risks and study notes: several paths are ABI-fragile and rely on front-end guarantees (`llvm_unreachable` on impossible vectorcall states, `AnyReg` intentionally unsupported outside stackmap/patchpoint); reading this file is easiest alongside the delegation tree in `X86CallingConv.td`.

## `sources/llvm-project/llvm/lib/Target/X86/X86CallingConv.h`
- Thin interface header declaring the generated/custom X86 argument and return calling-convention entrypoints `CC_X86` and `RetCC_X86`.
- It depends on `CallingConvLower.h`, `CallingConv.h`, and X86 target descriptors so TableGen-generated and hand-written code share the same ABI hooks.
- Study note: this file is purely linkage/API surface; the real semantics live in `X86CallingConv.td` plus custom helpers from `X86CallingConv.cpp`.

## `sources/llvm-project/llvm/lib/Target/X86/X86CallingConv.td`
- TableGen specification for most X86 ABI behavior: root argument/return conventions, subtarget-conditional delegation, regcall/vectorcall/Swift/HiPE/GHC/Intel OpenCL/interrupt/MCU variants, and the callee-saved register sets tied to those ABIs.
- Important structure starts with predicate helpers (`CCIfSubtarget`, `CCIfRegCallv4`, `CCIfIsVarArgOnWin`), register-class bundles for regcall, then a large set of `CallingConv` defs culminating in root `CC_X86`/`RetCC_X86`; it also encodes stack-slot sizes/alignment, shadow-register behavior, indirect passing on Win64, and special promotion rules for mask/vector booleans and i128/fp128.
- Risks and study notes: ordering is semantically critical because earlier rules shadow later ones; comments document ABI quirks such as non-AH multi-i8 returns, Win64 vector indirection, and byval-before-register assignment for `PreserveNone`; generated code is included from `X86GenCallingConv.inc`.

## `sources/llvm-project/llvm/lib/Target/X86/X86CleanupLocalDynamicTLS.cpp`
- Machine pass for ELF local-dynamic TLS that reuses one computed module TLS base along a dominator subtree, replacing repeated `TLS_base_addr32/64` calls with copies.
- Core flow is `shouldSkipLocalDynamicTLS` using `X86MachineFunctionInfo::getNumLocalDynamicTLSAccesses`, then `cleanupLocalDynamicTLS`/`VisitNode`; first TLS-base call on a dominator path gets a new virtual register via `SetRegister`, later calls are rewritten by `ReplaceTLSBaseAddrCall`.
- Study notes and risks: the optimization is purely dominator-based and CFG-preserving, so it is path-sensitive only to dominance, not to value equivalence beyond that; it skips entirely unless there are at least two recorded local-dynamic accesses.

## `sources/llvm-project/llvm/lib/Target/X86/X86CmovConversion.cpp`
- Profitability-driven Machine SSA pass that converts eligible X86 `CMOV` groups into diamond CFG with a conditional branch plus PHIs, primarily for innermost loops where branch speculation beats serialized conditional moves.
- Important knobs are `-x86-cmov-converter`, `-x86-cmov-converter-threshold`, `-x86-cmov-converter-force-mem-operand`, and `-x86-cmov-converter-force-all`; `collectCmovCandidates` groups consecutive CMOVs sharing one EFLAGS def, `checkForProfitableCmovCandidates` uses sched-model latency and mispredict penalty, and `convertCmovInstsToBranches` rewrites CFG, optionally unfolding memory-operand CMOVs into explicit false-path loads.
- Risks and study notes: normal profitability mode excludes load CMOVs unless forced, rejects zero-extension-sensitive uses (`SUBREG_TO_REG`), and only handles same/opposite conditions in consecutive groups; it also short-circuits entirely when SelectOptimize is enabled, so pipeline context matters.

## `sources/llvm-project/llvm/lib/Target/X86/X86CodeGenPassBuilder.cpp`
- X86 target-specific codegen pipeline builder for the new pass manager, wiring target passes into IR, ISel, Machine SSA, pre/post-regalloc, pre-emit, and asm-printer stages.
- Notable integration points: IR adds AMX lowering, interleaved-access and partial-reduction optimizations, indirect-branch expansion, CFGuard, and optional JMC instrumentation; machine pipeline adds TLS cleanup after ISel, `X86CmovConversionPass` in ILP opts, `X86CallFrameOptimizationPass` and `X86AvoidStoreForwardingBlocksPass` pre-regalloc, and `X86CompressEVEXPass`/`X86AvoidTrailingCallPass` late.
- Study notes and risks: this file is the best map for pass ordering constraints; many target passes are still marked `TODO` for NPM porting, so visible behavior here is only the currently migrated subset.

## `sources/llvm-project/llvm/lib/Target/X86/X86Combine.td`
- GlobalISel combiner specification for X86, defining the target’s pre- and post-legalizer combiner implementations and the combine groups they run.
- `all_x86combines` deliberately includes only a subset of generic combines, `X86PreLegalizerCombiner` uses that broad group, and `X86PostLegalizerCombiner` narrows to `redundant_or`, FP constant folding, identity combines, and copy propagation.
- Study notes and risks: the comment makes the limitation explicit: X86 GISel vector support/open issues still block broader combine coverage, so this file defines a conservative target combiner surface.

## `sources/llvm-project/llvm/lib/Target/X86/X86CompressEVEX.cpp`
- Late machine pass that shrinks EVEX instructions to VEX/legacy or simpler EVEX forms when semantics allow, primarily for code size and decode efficiency.
- Core logic lives in `CompressEVEXImpl`, backed by generated mapping tables from `X86GenInstrMapping.inc`; it rejects masked/L2 forms, high registers that require EVEX, and unsafe immediates, performs opcode-specific immediate rewrites, can turn some NDD/NF forms into older encodings, and recognizes `VPMOV*2M + KMOV -> MOVMSK` patterns.
- Risks and study notes: correctness depends on many encoding-side predicates and custom fixups, so the helper checks are the important reading path; the pass requires `NoVRegs`, annotates conversions via asm-printer flags, and has explicit assertions around APX relocation handling and table sort order.

## `sources/llvm-project/llvm/lib/Target/X86/X86DomainReassignment.cpp`
- Machine SSA optimization that tries to move whole virtual-register “closures” from GPR classes into AVX-512 mask-register classes when the closure can be converted instruction-for-instruction and the cost model predicts fewer cross-domain copies.
- Main abstractions are `Closure`, the `InstrConverterBase` family, and `initConverters`, which registers specific GPR-to-K conversions such as `MOV`, bitwise ops, shifts, and some zero-extends; `buildClosure` grows through defs/uses while excluding address-computation users, and `reassign` mutates register classes plus instruction forms.
- Risks and study notes: only GPR->mask is supported and only when AVX512+BWI are available; profitability is a very simple extra-instruction cost sum; one visible anomaly is `EnclosedEdges[Reg] = C.getID()` inside the worklist loop, which appears to record the seed register instead of `CurReg` and is worth auditing.

## `sources/llvm-project/llvm/lib/Target/X86/X86DynAllocaExpander.cpp`
- Pass that expands `DYN_ALLOCA_32/64` pseudos into concrete stack adjustment sequences, choosing among plain subtract, touch-then-subtract, or full probing depending on estimated stack safety.
- Key pieces are `getDynAllocaAmount`, `computeLowerings`, `getLowering`, and `lower`; the analysis walks CFG in reverse postorder, tracks a conservative “distance from last touched stack byte”, treats calls/push/pop as stack touches, respects target stack-probe size, and honors the `no-stack-arg-probe` function attribute.
- Study notes and risks: only constant `MOVri` allocation amounts are recognized exactly, arbitrary SP modifications force the analysis to “unknown”, and probe lowering delegates to frame lowering via `emitStackProbe`; x32 is handled explicitly by separating target bitness from pseudo width.
