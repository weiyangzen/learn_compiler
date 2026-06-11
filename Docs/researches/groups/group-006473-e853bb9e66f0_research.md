## `sources/llvm-project/llvm/lib/Target/ARM/ARMBaseInstrInfo.h`
- Purpose: central ARM `TargetInstrInfo` interface layer. It declares most ARM backend instruction semantics used after ISel: branch analysis/insertion, predication, stack-slot loads/stores, rematerialization, latency/scheduling queries, outlining, pipelining, and machine verifier hooks.
- Important symbols: `ARMBaseInstrInfo` stores `const ARMSubtarget &Subtarget`, exposes `getUnindexedOpcode()` and `expandLoadStackGuard()` as target-variant extension points, and overrides many `TargetInstrInfo` hooks. Small inline helpers like `predOps`, `condCodeOp`, `t1CondCodeOp`, `isUncondBranchOpcode`, `isCondBranchOpcode`, `isIndirectCall`, `isLegalAddressImm`, `isGather/Scatter`, and `isMVEVectorInstruction` are shared classification utilities.
- Dependencies/config: pulls in generated instruction metadata via `ARMGenInstrInfo.inc`, ARM opcode/feature constants from `ARMBaseInfo`/`ARMMCTargetDesc`, and generic CodeGen IR/MIR classes. Many APIs are tightly coupled to ARM condition codes (`ARMCC`), CPSR modeling, Thumb/Thumb2/MVE opcode sets, and machine outliner support.
- Integration role: this is the contract consumed by frame lowering, branch relaxation/placement, schedulers, GlobalISel lowering, outlining, and post-RA pseudo expansion. Free helpers at file scope are reused across other ARM backend source files.
- Risks/study notes: the header embeds a large amount of ABI- and encoding-sensitive policy as opcode lists and comments; keeping those lists synchronized with new opcodes is error-prone. Several APIs depend on exact operand positions (`getFramePred`, pred operands, address-mode immediates), so small MI format changes can silently break multiple passes.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMBaseRegisterInfo.cpp`
- Purpose: base implementation of ARM `TargetRegisterInfo`, covering callee-saved policy, reserved registers, register allocation hints, frame/base pointer decisions, frame-index elimination, and some coalescing heuristics.
- Important symbols: `getCalleeSavedRegs()` selects save lists from calling convention, interrupt attributes, Swift attrs, Darwin/Windows split-push variants, and subtarget features. `getReservedRegs()` reserves SP/PC/FPSCR/APSR, frame/base pointer, optional `R9`, missing `D16-D31`, and `ZR`. Frame logic is concentrated in `hasBasePointer`, `canRealignStack`, `needsFrameBaseReg`, `isFrameOffsetLegal`, `materializeFrameBaseRegister`, `resolveFrameIndex`, and `eliminateFrameIndex`.
- Dependencies/config: depends on `ARMSubtarget`, `ARMFrameLowering`, `ARMFunctionInfo`, generated CSR tables from `ARMGenRegisterInfo.inc`, and address-mode decoders in `ARMAddressingModes`. Uses `ARMBaseInstrInfo` helpers like `rewriteARMFrameIndex`, `rewriteT2FrameIndex`, `emitARMRegPlusImmediate`, and `emitT2RegPlusImmediate`.
- Integration role: this code determines how PEI, scavenging, register allocation, stack access rewriting, and constant-pool materialization operate for ARM/Thumb variants. It is the bridge between abstract frame indices and concrete ARM addressing modes.
- Risks/study notes: many heuristics are conservative and architecture-mode-specific, especially for Thumb1/Thumb2 stack access and emergency spill reachability. `needsFrameBaseReg()` explicitly uses rough estimates (`Offset += 128`) and comments label some logic as SWAG, so this area is worth studying for spill/regression sensitivity. Frame-index elimination also assumes non-Thumb1 here and relies on exact opcode/address-mode encoding rules.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMBaseRegisterInfo.h`
- Purpose: declaration surface for the ARM base register-info implementation shared by ARM variants.
- Important symbols: `ARMRI::{RegPairOdd, RegPairEven, RegLR}` define custom register-allocation hints; `ARMBaseRegisterInfo` carries `BasePtr = ARM::R6` and declares all major overrides for callee-saved masks, reserved regs, pointer/cross-copy classes, frame/base pointer handling, scavenging requirements, frame-index elimination, and coalescing.
- Dependencies/config: includes ARM base info, generic `TargetRegisterInfo`, `MachineInstr`, and calling-convention types. Generated register metadata comes from `ARMGenRegisterInfo.inc`.
- Integration role: provides the ABI-facing and frame-lowering-facing API contract implemented in the `.cpp`, and is included by instruction-info code and other ARM backend components.
- Risks/study notes: the header exposes several non-`override` target utilities (`getCalleeSavedRegsViaCopy`, `getTLSCallPreservedMask`, `getLocalAddressRegister`, `emitLoadConstPool`) that backend passes may depend on directly. `BasePtr` being fixed to `R6` is a notable backend convention to track.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMBasicBlockInfo.cpp`
- Purpose: block-size and offset utility implementation used to reason about ARM/Thumb block layout and branch reachability.
- Important symbols: `mayOptimizeThumb2Instruction()` flags opcodes whose size may shrink later; `computeBlockSize()` accumulates per-block size, unknown-alignment state, and post-block alignment; `getOffsetOf()` computes MI offsets; `isBBInRange()` checks branch displacement reachability with ARM/Thumb PC bias; `adjustBBOffsetsAfter()` incrementally recomputes downstream offsets/known bits.
- Dependencies/config: uses `ARMBaseInstrInfo::getInstSizeInBytes`, ARM opcodes, and `MachineFunction`/`MachineBasicBlock` numbering. Thumb mode changes both PC adjustment and uncertainty handling.
- Integration role: supports block placement and likely branch/jump-table relaxation style passes by giving conservative offsets even when inline asm or shrinkable Thumb2 instructions are present.
- Risks/study notes: size/offsets are intentionally worst-case estimates, not exact layout. That avoids unsafe range assumptions but can prevent profitable layout choices. `adjustBBOffsetsAfter()` assumes at most two blocks changed before it is called, which is a subtle contract with callers.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMBasicBlockInfo.h`
- Purpose: declares the lightweight data model and helper class for conservative per-basic-block layout accounting.
- Important symbols: `UnknownPadding()` computes worst-case padding from partially known low bits; `BasicBlockInfo` stores `Offset`, `Size`, `KnownBits`, `Unalign`, and `PostAlign`, with helpers `internalKnownBits()`, `postOffset()`, and `postKnownBits()`. `ARMBasicBlockUtils` owns the vector of these records and exposes block-size/range adjustment helpers.
- Dependencies/config: depends on `ARMBaseInstrInfo`, `ARMMachineFunctionInfo`, `MathExtras`, and `Align`. Thumbness is cached from `ARMFunctionInfo`.
- Integration role: this header packages the conservative layout model reused by `ARMBlockPlacement` and any other pass needing quick offset/range reasoning without full final assembly layout.
- Risks/study notes: correctness depends on interpreting `KnownBits`/`Unalign` precisely; it is easy to misread these as exact offsets. `PostAlign` models terminator-emitted alignment directives, so branch range reasoning must use `postOffset` rather than naive `Offset + Size`.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMBlockPlacement.cpp`
- Purpose: machine-function pass that rearranges basic blocks for ARM LOB/WLS loops, specifically to avoid backwards `WhileLoopStart` branches when possible.
- Important symbols: `ARMBlockPlacement` pass uses `ARMBasicBlockUtils`, `MachineLoopInfo`, and a `RevertedWhileLoops` list. Core routines are `findWLSInBlock`, `findWLS`, `fixBackwardsWLS`, `processPostOrderLoops`, `moveBasicBlock`, and `revertWhileToDoLoop`.
- Dependencies/config: enabled only when `ARMSubtarget::hasLOB()` is true. It relies on MVE tail-predication helpers such as `isWhileLoopStart`, `getWhileLoopStartTargetBB`, and `RevertWhileLoopStartLR`, and on `ARMBaseInstrInfo` for branch classification/building.
- Integration role: this pass is a post-ISel/post-loop-analysis CFG layout fixer. It either reorders blocks while preserving CFG semantics or rewrites a WLS into compare/conditional-branch plus DLS form when layout cannot safely make the branch forward.
- Risks/study notes: `moveBasicBlock()` preserves CFG by synthesizing explicit unconditional branches where layout fallthrough used to exist; that is subtle and easy to get wrong if terminator patterns expand. Range/layout correctness also depends on immediately recomputing block numbers and `BBUtils` offsets after edits. The pass only handles a narrow class of loop-branching issues.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMBranchTargets.cpp`
- Purpose: hardening pass that inserts Thumb BTI/PACBTI landing instructions for indirect control-flow protection on ARM v8.1-M style branch target enforcement.
- Important symbols: `ARMBranchTargets` pass with `runOnMachineFunction()` and helper `addBTI()`. It inserts `ARM::t2BTI` by default, or upgrades a leading `ARM::t2PAC` in the entry block into `ARM::t2PACBTI`.
- Dependencies/config: gated by `ARMFunctionInfo::branchTargetEnforcement()`. Uses `ARMInstrInfo`, `MachineInstrBuilder`, and basic-block properties such as `isMachineBlockAddressTaken`, `isIRBlockAddressTaken`, and `isEHPad`.
- Integration role: runs as a CFG-preserving machine pass that annotates function entry and address-taken/landing-pad blocks so indirect calls/branches trap on invalid targets when hardware enforcement is active.
- Risks/study notes: insertion point intentionally skips meta instructions, including EH labels, so debug/unwind placement matters. The pass explicitly excludes jump-table destinations in ARM/Thumb1 PACBTI-unsupported modes; that boundary is an important design constraint.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMCallLowering.cpp`
- Purpose: GlobalISel call-lowering implementation for ARM, covering formal args, calls, and returns.
- Important symbols: `isSupportedType()` is the front-door filter and currently accepts only simple scalar integer/FP types plus homogeneous arrays/structs; 64-bit support is effectively limited to `f64`. `ARMOutgoingValueHandler` and `ARMIncomingValueHandler` implement ABI register/stack assignments, including custom handling for split `f64`. `lowerReturnVal`, `lowerReturn`, `lowerFormalArguments`, `lowerCall`, and `enableBigEndian()` are the top-level entry points.
- Dependencies/config: depends on `ARMTargetLowering` calling-convention assigners, `ARMSubtarget`, `ARMBaseInstrInfo` helpers (`predOps`, `getBLXOpcode`, `gettBLXrOpcode`, `getBLXpredOpcode` indirectly via `getCallOpcode`), GlobalISel MIR builder utilities, and a hidden CLI flag `enable-arm-gisel-bigendian`.
- Integration role: this is the ARM GlobalISel ABI bridge from generic IR-level call signatures to machine registers, stack slots, regmasks, call-sequence pseudos, and return-value copies.
- Risks/study notes: support is deliberately incomplete: no Thumb1-only, no long calls, no varargs, no byval lowering here, and very limited type coverage. Endianness-sensitive `f64` splitting/merging is handled manually; that is a high-risk correctness area. `CallReturnHandler` adds implicit defs to the call instruction rather than live-ins, which is easy to miss when tracing dataflow.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMCallLowering.h`
- Purpose: declaration of the ARM GlobalISel call-lowering class.
- Important symbols: `ARMCallLowering` derives from `CallLowering` and overrides `lowerReturn`, `lowerFormalArguments`, `lowerCall`, and `enableBigEndian`; private helper `lowerReturnVal` factors shared return ABI logic.
- Dependencies/config: thin interface over `ARMTargetLowering`, `MachineIRBuilder`, `MachineInstrBuilder`, and LLVM calling-convention infrastructure.
- Integration role: included by ARM GlobalISel setup code to register call lowering for the target.
- Risks/study notes: the header is small, but it signals that ARM’s call lowering is intentionally custom rather than table-only; most interesting behavior is in the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMCallingConv.cpp`
- Purpose: custom calling-convention routines that supplement TableGen-generated ARM CC lowering.
- Important symbols: `f64AssignAPCS`, `f64AssignAAPCS`, and `f64RetAssign` implement paired-register and mixed reg/stack handling for `f64`/`v2f64`; `CC_ARM_AAPCS_Custom_Aggregate` handles AAPCS VFP HFA/HVA contiguous-register allocation; `CC_ARM_AAPCS_Custom_f16`, `CC_ARM_AAPCS_VFP_Custom_f16`, and `CC_ARM_AAPCS_Common_Custom_f16_Stack` implement ARM-specific `f16`/`bf16` rules. The file ends by including `ARMGenCallingConv.inc`.
- Dependencies/config: uses `CCState`, `CCValAssign`, ARM register lists (`R`, `S`, `D`, `Q`), `MachineFunction` data layout/stack alignment, and `ARMSubtarget` context via `CCState`.
- Integration role: invoked by SelectionDAG/GlobalISel calling-convention assignment flows when the TableGen rules delegate to named custom handlers. It fills the gaps where allocation needs multi-step stateful logic.
- Risks/study notes: aggregate handling depends on `PendingLocs` state and `InConsecutiveRegs` flags across members, so ordering is critical. Several paths intentionally “waste” otherwise remaining argument registers to preserve ABI alignment guarantees. Big-endian stack-slot handling for `f16`/`bf16` is explicitly encoded by forcing 32-bit stack slots.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMCallingConv.h`
- Purpose: public declarations for ARM calling-convention assignment entry points used by generated and hand-written lowering code.
- Important symbols: declarations for `CC_ARM_AAPCS`, `CC_ARM_AAPCS_VFP`, `CC_ARM_APCS`, `CC_ARM_APCS_GHC`, `FastCC_ARM_APCS`, the Windows CFG checker CC, and matching return CC analyzers.
- Dependencies/config: depends only on generic `CallingConvLower.h`.
- Integration role: this header is the linkage point between callers and the generated/custom CC implementations spread across `.td` and `.cpp`.
- Risks/study notes: the file is purely declarative; the main study value is mapping these names back to the `.td` definitions and `.cpp` custom helpers.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMCallingConv.td`
- Purpose: TableGen specification of ARM calling conventions and callee-saved register lists.
- Important symbols/config: defines `CC_ARM_APCS`, `RetCC_ARM_APCS`, `FastCC_ARM_APCS`, `CC_ARM_APCS_GHC`, `CC_ARM_AAPCS_Common`, `RetCC_ARM_AAPCS_Common`, `CC_ARM_AAPCS`, `RetCC_ARM_AAPCS`, `CC_ARM_AAPCS_VFP`, `RetCC_ARM_AAPCS_VFP`, and `CC_ARM_Win32_CFGuard_Check`. It also defines many CSR sets such as `CSR_AAPCS`, `CSR_iOS`, `CSR_FIQ`, split-push variants, SwiftError/SwiftTail variants, and interrupt-specific FP/NEON save lists.
- Dependencies/config: uses TableGen CC combinators (`CCIfType`, `CCAssignToReg`, `CCAssignToStackWithShadow`, `CCCustom`, `CCDelegateTo`, `CCIfConsecutiveRegs`, etc.) plus ARM register names. Custom hooks named here are implemented in `ARMCallingConv.cpp`.
- Integration role: this file is the ABI policy source that generates large parts of ARM argument/return assignment and preserved-register masks consumed by register info, call lowering, and general call ABI code.
- Risks/study notes: many ABI subtleties are encoded declaratively here: aligned `i64/f64` pairs, Swift special registers, HFA/HVA handling, byval rules, iOS deviations, and interrupt save sets. Because register-save list order affects frame index slot allocation, the comments about push order are operationally significant, not just documentation.
