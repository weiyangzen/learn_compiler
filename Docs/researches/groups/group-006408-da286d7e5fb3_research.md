## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64RegisterInfo.cpp`

- **Purpose:** Concrete `TargetRegisterInfo` implementation for AArch64 machine codegen. It centralizes callee-saved policy, preserved masks, reserved-register policy, frame/base-pointer behavior, frame-index elimination, register-allocation hints, and a few debug/unwind hooks.
- **Important symbols:** `getCalleeSavedRegs`, `getCallPreservedMask`, `getReservedRegs`, `hasBasePointer`, `eliminateFrameIndex`, `getRegAllocationHints`, `shouldCoalesce`, and `regNeedsCFI` are the main policy entry points. `createScratchRegisterForInstruction` and `getOffsetOpcodes` handle tricky frame/tag/debug cases.
- **Dependencies/configuration:** Heavily depends on generated data from `AArch64GenCallingConv.inc` and `AArch64GenRegisterInfo.inc`, plus `AArch64FrameLowering`, `AArch64InstrInfo`, `AArch64FunctionInfo`, `AArch64Subtarget`, and SME/SVE-specific helpers. Behavior is gated by calling convention, target OS, subtarget features, and function attributes like `SwiftError`, `ShadowCallStack`, `SpeculativeLoadHardening`, and SME/SVE flags.
- **Integration role:** This is the backend policy hub that the register allocator, frame lowering, scavenger, unwinder/debug emission, and call lowering all consult. The `.td` register model feeds it; this file turns that static register description into per-function decisions.
- **Risks/quirks:** Much logic assumes generated register ordering and subregister numbering remain stable, especially around `_HI`, `zsub*`, and tuple handling. Reserved-register policy is platform-sensitive and easy to regress for Darwin/Windows/Arm64EC/LFI/SME. One visible code smell is `isArgumentRegister()`’s `CallingConv::Win64` vararg branch, which calls `HasReg(...)` without returning its result.
- **Study notes:** The most valuable reading path is `getCalleeSavedRegs`/`getCallPreservedMask` first, then reserved-register logic, then frame-index elimination. The register-allocation-hint code is unusually important for SVE/SME tuple quality and for avoiding extra `movprfx`/copy traffic.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64RegisterInfo.h`

- **Purpose:** Public declaration of the AArch64 register-info layer; it defines the backend-facing contract implemented in `AArch64RegisterInfo.cpp`.
- **Important symbols:** Declares CSR/preserved-mask hooks (`getCalleeSavedRegs`, `getCallPreservedMask`, `getTLSCallPreservedMask`, `getWindowsStackProbePreservedMask`), reserved-register queries, frame-index/materialization hooks, register-allocation hints, `regNeedsCFI`, and `shouldCoalesce`.
- **Dependencies/configuration:** Includes generated `AArch64GenRegisterInfo.inc`; forward-declares `MachineFunction`, `RegScavenger`, `TargetRegisterClass`, and `Triple`. The stored `Triple &TT` lets implementation choose Darwin vs ELF behavior.
- **Integration role:** Used by the rest of the AArch64 backend as the typed façade over generated register metadata. The cost hooks (`getCSRCost`, `getCSRFirstUseCost`) also feed allocator heuristics.
- **Risks/quirks:** This interface mixes core virtual overrides with AArch64-only helper APIs, so callers need to know which methods are generic backend hooks vs target-private utilities. Semantics such as “strictly reserved” vs “reserved for RA” are intentionally distinct.
- **Study notes:** Read this header alongside the `.cpp` and `.td` file: header shows the surface area, `.cpp` shows policy, `.td` shows the underlying register universe.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64RegisterInfo.td`

- **Purpose:** TableGen source for the AArch64 register universe: physical registers, subregister indices, register classes, tuple classes, asm operands, parser/decoder hooks, debug register numbers, and register categories.
- **Important symbols/configuration:** Defines `AArch64Reg`, core subregs (`sub_32`, `bsub`/`hsub`/`ssub`/`dsub`/`zsub`), artificial `_hi` subregs for lane-mask precision, numbered tuple subregs (`zsub0..3`, `qsub0..3`, `dsub0..3`), GPR/FPR classes, SVE predicate/data classes, SME ZA tile hierarchy (`ZAQ* -> ZAD* -> ZAS* -> ZAH* -> ZAB0 -> ZA`), and special fixed registers like `FFR`, `VG`, `FPCR`, `FPMR`, `FPSR`.
- **Dependencies/configuration:** Encodes many assembler/disassembler hooks as strings such as `ParserMethod`, `PredicateMethod`, `RenderMethod`, `EncoderMethod`, and `DecoderMethod`. It also sets `DwarfRegNum`/aliases that the debug/unwind path consumes.
- **Integration role:** Generates register-info artifacts used by `AArch64RegisterInfo.h/.cpp` and likely other backend pieces. It is the ABI/binary-tooling source of truth for register numbering, aliasing, tuple layout, and allocatability.
- **Risks/quirks:** Several comments explicitly state that code depends on consecutive numbering for `zsub*`, `qsub*`, `dsub*`, and `_HI` ranges; changing declaration order can silently break C++ logic. Artificial `_HI` registers exist only to support correct subregister-liveness/lane-mask behavior, so they are semantically important even though not addressable.
- **Study notes:** The file is easiest to read in layers: GPRs first, then NEON scalar/vector regs, then tuple/list operands, then SVE predicate/data regs, then SME matrix/tile regs. Keep an eye on `let isAllocatable = 0` regions: they explain what the allocator must never hand out.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SIMDInstrOpt.cpp`

- **Purpose:** Machine-level AArch64 optimization pass that rewrites a small set of high-latency SIMD forms into cheaper instruction sequences based on scheduling-model latency.
- **Important symbols:** `AArch64SIMDInstrOptImpl`, `shouldReplaceInst`, `shouldExitEarly`, `reuseDUP`, `optimizeVectElement`, `optimizeLdStInterleave`, `processSeqRegInst`, and the `IRT` replacement table. `NumModifiedInstr` tracks effectiveness.
- **Dependencies/configuration:** Uses `TargetSchedModel` and `MCInstrDesc` latency only; cache keys are `(opcode, CPU string)` for replacement decisions and CPU string alone for interleave early-exit. Relies on `AArch64InstrInfo` opcodes and register classes like `FPR64RegClass`/`FPR128RegClass`.
- **Integration role:** Runs as a `MachineFunctionPass`/new-PM machine pass after MIR exists. It rewrites indexed floating-point vector ops into `DUP + non-indexed op`, and rewrites `ST2`/`ST4` interleaved stores into `ZIP* + STP`.
- **Risks/quirks:** Profitability is latency-only; it ignores throughput, code size, register pressure, and spill side effects. `reuseDUP` only scans backward in the same basic block, so reuse is intentionally local. Despite “Load/Store Interleaving” naming, visible transformations only cover `ST2` and `ST4`.
- **Study notes:** The pass is intentionally narrow and hardcoded. Read `IRT` first to see supported store rewrites, then `optimizeVectElement` for the indexed-op rewrite shape, then `run()` to see how the two subpasses are sequenced and old instructions erased afterward.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SLSHardening.cpp`

- **Purpose:** AArch64 machine pass for straight-line speculation hardening. It inserts speculation barriers after returns/indirect branches and rewrites `BLR*`-style indirect calls through generated thunks.
- **Important symbols:** `ThunkKind`, `ThunksSet`, `SLSHardeningInserter`, `insertSpeculationBarrier`, `convertBLRToBL`, `populateThunk`, `hardenReturnsAndBRs`, and `hardenBLRs`. Thunk names use the fixed `__llvm_slsblr_thunk_` prefix.
- **Dependencies/configuration:** Depends on `AArch64Subtarget` hardening flags (`hardenSlsBlr`, `hardenSlsRetBr`, `hardenSlsNoComdat`) and on generic thunk infrastructure from `IndirectThunks.h`. Pointer-auth thunks request `+pauth` target attrs.
- **Integration role:** Works at MIR/module level: it can create new thunk functions in `MachineModuleInfo`, normalize their bodies, emit `MOV x16, xN` as `ORRXrs`, then branch via `BR`/`BRAA`/`BRAB`/`BRAAZ`/`BRABZ` and end with a barrier. Original `BLR*` instructions become `BL thunk_symbol`.
- **Risks/quirks:** Correctness relies on prior codegen not producing hardenable `BLR*` using `x16`, `x17`, or `lr`; the file documents that assumption but does not enforce it at rewrite time. Internal register-index mapping assumes AArch64 GPR numbering stability, especially around `FP` and `XZR`.
- **Study notes:** The key split is “barrier after control-flow terminator” vs “indirect call thunking.” `populateThunk()` is the best place to understand the exact emitted mitigation sequence and why SB is deliberately avoided inside thunks.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SMEAttributes.cpp`

- **Purpose:** Implementation of helper logic for parsing, validating, and enriching AArch64 SME function/call attributes, especially around streaming mode and ZA/ZT0 state.
- **Important symbols:** `SMEAttrs::validate`, `SMEAttrs(AttributeList)`, `addKnownFunctionAttrs`, `SMECallAttrs::requiresSMChange`, and `SMECallAttrs(CallBase, RTLIB info)`.
- **Dependencies/configuration:** Reads string-valued function attributes such as `aarch64_pstate_sm_enabled`, `aarch64_in_za`, `aarch64_new_zt0`, and `aarch64_za_state_agnostic`. It also maps known runtime libcalls via `RTLIB::RuntimeLibcallsInfo`.
- **Integration role:** Supplies a compact bitmask interpretation layer for call lowering / SME ABI decisions. The runtime-libcall enrichment avoids needing explicit IR attrs on known helper routines.
- **Risks/quirks:** Validation is `assert`-based, so invalid combinations are guarded in debug builds, not via recoverable diagnostics here. Direct-call constructor logic also asserts that callsite SME attrs do not contradict the callee declaration. `invoke` is treated specially by clearing callee ZA-agnostic state.
- **Study notes:** The runtime-libcall table is small but important: SME ABI helper routines are marked `SM_Compatible` and sometimes `SME_ABI_Routine`, which directly affects later lazy-save and mode-switch decisions.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SMEAttributes.h`

- **Purpose:** Declares the `SMEAttrs` and `SMECallAttrs` abstractions used to reason about SME ACLE attributes without repeated string matching.
- **Important symbols/configuration:** `StateValue` encodes `None/In/Out/InOut/Preserved/New`; `Mask` defines the manual bit layout for streaming flags, `SME_ABI_Routine`, `ZA_State_Agnostic`, and packed ZA/ZT0 state fields. Query helpers expose higher-level predicates like `hasPrivateZAInterface`, `sharesZT0`, `requiresLazySave`, and `requiresPreservingAllZAState`.
- **Dependencies/configuration:** Includes `llvm/IR/Function.h` and forward-declares `CallBase`, `AttributeList`, and `RTLIB::RuntimeLibcallsInfo`. The bitfield layout is entirely manual, with `ZA_Shift/ZA_Mask` and `ZT0_Shift/ZT0_Mask`.
- **Integration role:** This header is the type-safe policy layer between raw IR attributes/runtime-libcall metadata and backend decisions about streaming-mode transitions and ZA/ZT0 preservation.
- **Risks/quirks:** Because the encoding is manual, any new SME attribute must update both bit assignments and query/validation logic consistently. `callee()` is context-sensitive for indirect calls: it returns callsite attrs instead of declaration attrs.
- **Study notes:** Start with `SMEAttrs`’ query methods to understand the vocabulary, then read `SMECallAttrs`’ policy helpers. The distinction between shared/private/agnostic ZA interfaces is the central concept that later codegen decisions build on.
