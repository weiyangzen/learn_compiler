## `sources/llvm-project/llvm/lib/Target/X86/X86FixupLEAs.cpp`
Purpose: post-RA X86 machine pass that rewrites address computations around `LEA`. It both creates LEAs from nearby reg-producing instructions when `leaUsesAG()` favors AGU usage, and removes/splits LEAs into `ADD`/`INC`/`DEC`/`SUB` forms when microarchitecture or code size makes LEA undesirable.

Important symbols/configuration:
- `FixupLEAsImpl` holds the actual logic; `FixupLEAsLegacy` and `X86FixupLEAsPass::run` are legacy/new-PM wrappers.
- Subtarget knobs drive behavior: `slowLEA()`, `slow3OpsLEA()`, `leaUsesAG()`, `slowIncDec()`, `useLeaForSP()`.
- `postRAConvertToLEA` only converts a small safe opcode set after register allocation, relying on `convertToThreeAddress`.
- `optTwoAddrLEA`, `optLEAALU`, `processInstructionForSlowLEA`, and `processInstrForSlow3OpLEA` are the main transforms.
- Size bias is block-sensitive via `shouldOptimizeForSize(&MBB, PSI, MBFI)`.

Dependencies/integration:
- Uses `X86InstrInfo`, `X86RegisterInfo`, `TargetSchedModel`, profile summary, and machine block frequency info.
- Operates on physical registers only (`setNoVRegs()` required).
- Preserves CFG analyses but mutates machine instructions and debug substitutions.

Risks:
- Heuristics are latency-distance based (`INSTR_DISTANCE_THRESHOLD = 5`) and depend on schedule model accuracy.
- Several transforms require dead `EFLAGS`; mis-modeling liveness would change flags semantics.
- `runOnMachineFunction` unconditionally returns `true`, so the pass reports changes even if no instruction changed.
- `LEA64_32r` handling carries special implicit uses and has explicit TODO/FIXME notes.

Study notes:
- Read in two passes per block: first removes/rewrites existing LEAs, second opportunistically creates LEAs for base/index producers.
- The `optLEAALU` pattern is notable: it replaces `lea` feeding `add/sub` with two ALU ops if register interference and flag constraints permit.
- Debug info is actively maintained with `substituteDebugValuesForInst`.

## `sources/llvm-project/llvm/lib/Target/X86/X86FixupSetCC.cpp`
Purpose: fixes the classic `setcc` + `movzx` zero-extension pattern after instruction selection to avoid partial-register stalls and sometimes reduce code size. Preferred rewrites are `xor-zero + setcc` or `setzucc`-based sequences on targets with zero-upper support.

Important symbols/configuration:
- `fixupSetCC` is the whole transform; legacy/new-PM wrappers are thin.
- It looks for `X86::SETCCr` or `X86::SETZUCCr` whose GR8 result feeds `X86::MOVZX32rr8`.
- `ST->hasZU()` selects `SETZUCCr`/`IMPLICIT_DEF` path; otherwise it inserts `MOV32r0` before the last eflags-defining instruction.
- Register class restriction is critical: 64-bit uses `GR32RegClass`; 32-bit uses `GR32_ABCDRegClass`.

Dependencies/integration:
- Uses `MachineRegisterInfo` def-use walks and target register classes from `X86Subtarget`.
- Rewrites `MOVZX32rr8` into `INSERT_SUBREG` of an 8-bit `setcc` result into a zeroed 32-bit virtual register.
- Redirects debug instruction numbers through `makeDebugValueSubstitution`.

Risks:
- It only tracks the most recent `EFLAGS` def in a linear scan; correctness depends on the local instruction order being the relevant producer for the `setcc`.
- It accepts extra uses of the `setcc` result, so non-`movzx` uses remain; that is intended but worth remembering when tracing dataflow.
- If regclass constraining fails, it silently keeps the original pattern.

Study notes:
- This is a narrow peephole, but it is very target-specific and microarchitecture-motivated.
- The `SETZUCCr` path avoids an explicit zeroing instruction by materializing the upper bits separately with `IMPLICIT_DEF` + `INSERT_SUBREG`.

## `sources/llvm-project/llvm/lib/Target/X86/X86FixupVectorConstants.cpp`
Purpose: shrinks full-width vector constant-pool loads by replacing them with smaller constant loads plus broadcast, zero-upper scalar load, or sign/zero-extending load forms; it also converts EVEX memory-fold ops to broadcast-fold forms when possible.

Important symbols/configuration:
- `X86FixupVectorConstantsImpl::processInstruction` is the core dispatcher.
- Constant normalization helpers are substantial: `extractConstantBits`, `getSplatableConstant`, `rebuildConstant`, `rebuildSplatCst`, `rebuildZeroUpperCst`, `rebuildSExtCst`, `rebuildZExtCst`.
- `FixupEntry` tables encode candidate opcode, constant element count, memory bit width, and constant rebuild function.
- Feature gates are everywhere: `hasSSE2`, `hasSSE41`, `hasAVX2`, `hasDQI`, `hasBWI`, `hasVLX`, `hasAVX512`, `hasNoDomainDelayMov`, `hasOptSize`.

Dependencies/integration:
- Reads constants through `X86::getConstantFromPool`, rewrites constant-pool entries via `MachineConstantPool::getConstantPoolIndex`, and swaps MI descriptors.
- Uses `X86InstrFoldTables` for AVX512 broadcast-fold lookups.
- Sched model (`MCSchedModel`) influences profitability through `NewOpcPreferable`, balancing throughput/latency against constant-pool shrinkage.

Risks:
- Constant reconstruction is bit-level and permissive around `undef`; backend-only tolerance is explicit, but subtle type/bit-width mismatches would be easy to introduce.
- Many transforms depend on sorted `FixupEntry` tables by constant size; this is only `assert`-checked under `EXPENSIVE_CHECKS`.
- Profitability is heuristic: equal or near-equal scheduling cost defaults to smaller constants, which may not always be globally best.

Study notes:
- The file is essentially a large opcode-to-opcode reduction table backed by reusable constant-shape analyzers.
- It handles both data loads (`VMOV*`, `MOVDQ*`) and folded arithmetic/logical ops through `ConvertToBroadcast`.
- Good entry point for understanding constant-pool-aware post-RA peepholes in LLVM’s X86 backend.

## `sources/llvm-project/llvm/lib/Target/X86/X86FlagsCopyLowering.cpp`
Purpose: lowers machine-level `COPY` of `EFLAGS`, which cannot be rematerialized directly, by either eliminating the copy through APX NF variants or preserving individual conditions in GPRs via `setcc` and reconstructing flag uses with `test`/condition rewriting.

Important symbols/configuration:
- `X86FlagsCopyLoweringImpl` is the main engine; wrappers provide optional `MachineDominatorTree`.
- Statistics track rewrite style: `NumCopiesEliminated`, `NumSetCCsInserted`, `NumTestsInserted`, `NumAddsInserted`, `NumNFsConvertedTo`.
- `getClobberType` classifies instructions as `NoClobber`, `EvitableClobber`, or `InevitableClobber`; APX relocation compatibility is guarded by external `X86EnableAPXForRelocation`.
- Rewriters are split by consumer kind: `rewriteSetCC`, `rewriteArithmetic`, `rewriteMI`.
- `splitBlock` handles multiple conditional jumps in one block so each rewritten branch gets a clean CFG context.

Dependencies/integration:
- Relies heavily on machine SSA, def-use chains, CFG traversal (`idf_begin`, `ReversePostOrderTraversal`), and dominance.
- Uses target-specific condition helpers like `X86::getCondFromMI`, `X86::getCondFromSETCC`, `X86::GetOppositeBranchCondition`, and NF-variant mapping.
- Mutates live-ins for `EFLAGS` and can convert clobbering ops to NF instruction variants.

Risks:
- PHI-defined flag copies are explicitly unsupported and cause a fatal error.
- The dominance/live-in reasoning is intricate; unsupported non-dominating use patterns also hard-fail.
- The new-PM `run` returns `PreservedAnalyses::all()` when `Changed` is true and machine-pass preserved analyses when unchanged; that looks reversed relative to the normal contract and is worth scrutiny.
- CFG surgery around branch chains and PHIs is correctness-sensitive.

Study notes:
- The two-phase strategy matters: first try cheap NF elimination, then fall back to explicit condition preservation.
- Arithmetic users (`ADC`, `SBB`, rotates through carry, `SETB_C*`) are handled specially by recreating the needed carry state with `ADD8ri`.
- This file is a good example of late machine-level semantic recovery when an architectural register cannot be copied faithfully.

## `sources/llvm-project/llvm/lib/Target/X86/X86FloatingPoint.cpp`
Purpose: converts pseudo x87 register-file operations (`FP0`-`FP6`) into concrete x87 stack-register instructions, while maintaining exact stack state across CFG edges using edge bundles instead of splitting critical edges.

Important symbols/configuration:
- `FPS` owns the transformation; `X86FPStackifierLegacy`/`X86FPStackifierPass` are wrappers.
- Cross-block stack agreement is modeled with `LiveBundle`, keyed by `EdgeBundles`.
- Runtime stack model uses `Stack[8]`, `StackTop`, and `RegMap`; helper methods like `pushReg`, `popReg`, `moveToTop`, `duplicateToTop`, `adjustLiveRegs`, `shuffleStackTop` mutate both model and emitted code.
- Instruction classes are driven from `TSFlags & X86II::FPTypeMask` and dispatched to handlers such as `handleZeroArgFP`, `handleTwoArgFP`, `handleCompareFP`, `handleSpecialFP`.
- Large static opcode tables (`OpcodeTable`, `PopTable`, `ForwardST0Table`, etc.) map pseudos to concrete x87 encodings.

Dependencies/integration:
- Depends on `EdgeBundles` analysis for consistent live-in/live-out stack layouts across CFG edges.
- Uses `LiveRegUnits` to recompute kill/dead flags for FP regs before stackification.
- Handles calls, returns, copies, implicit defs, fake uses, and inline asm with dedicated logic because they interact with the physical x87 stack directly.

Risks:
- This pass is stateful and mutation-heavy; any mismatch between `Stack`, `RegMap`, and emitted instructions is catastrophic.
- Inline asm handling is complex and relies on exact operand-flag conventions (`t`, `u`, `f`, clobbers/defs/uses); malformed asm constraints surface as generic errors.
- Return/call handling assumes strict x87 ABI conventions and asserts on unexpected layouts.
- Several operations drop debug numbers after rewriting, so debug fidelity is intentionally reduced in transformed regions.

Study notes:
- The core idea is “register-file illusion over a stack machine”: pseudos are allocated like registers first, then this pass serializes them into legal x87 stack traffic.
- `bundleCFGRecomputeKillFlags`, `setupBlockStack`, and `finishBlockStack` are the cross-block backbone; the per-instruction handlers make sense once that model is understood.
- `handleSpecialFP` is the catch-all for non-regular cases and is the highest-value place to study unusual ABI/inline-asm interactions.
