## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIISelLowering.cpp`

**Purpose:** Implements a large part of AMDGPU SI/GCN SelectionDAG lowering. This chunk covers target lowering construction, operation legality/promote/custom rules, memory intrinsic metadata, calling convention argument/return lowering, call lowering including tail calls and chain calls, stack/fpenv lowering, special input register allocation, and the beginning of pseudo-instruction expansion for indirect registers and wave reductions.

**Important symbols/configuration:**
- `SITargetLowering::SITargetLowering`: central target setup. Registers legal classes for scalar/vector integer and FP types, then configures `ISD::*` operation actions as `Legal`, `Custom`, `Promote`, or `Expand` based heavily on `GCNSubtarget` feature predicates.
- Command-line options:
  - `amdgpu-disable-loop-alignment`
  - `amdgpu-use-divergent-register-indexing`
- Denormal helpers:
  - `denormalModeIsFlushAllF32`
  - `denormalModeIsFlushAllF64F16`
- ABI/calling convention methods:
  - `getRegisterTypeForCallingConv`
  - `getNumRegistersForCallingConv`
  - `getVectorTypeBreakdownForCallingConv`
  - `LowerFormalArguments`
  - `LowerReturn`
  - `LowerCall`
  - `LowerCallResult`
  - `CanLowerReturn`
- Kernel/special input allocation:
  - `allocateSpecialEntryInputVGPRs`
  - `allocateSpecialInputVGPRs`
  - `allocateSpecialInputVGPRsFixed`
  - `allocateSpecialInputSGPRs`
  - `allocateHSAUserSGPRs`
  - `allocatePreloadKernArgSGPRs`
  - `allocateSystemSGPRs`
  - `reservePrivateMemoryRegs`
- Memory/intrinsic handling:
  - `getTgtMemIntrinsic`
  - `getAddrModeArguments`
  - `isLegalAddressingMode`
  - `allowsMisalignedMemoryAccessesImpl`
  - `getOptimalMemOpType`
- Lowering helpers:
  - `lowerKernArgParameterPtr`
  - `lowerKernargMemParameter`
  - `convertArgType`
  - `convertABITypeToValueType`
  - `LowerDYNAMIC_STACKALLOC`
  - `LowerSTACKSAVE`
  - `lowerGET_ROUNDING`
  - `lowerSET_ROUNDING`
  - `lowerGET_FPENV`
  - `lowerSET_FPENV`
  - `lowerPREFETCH`
  - `lowerFP_EXTEND`
- Machine-instruction expansion helpers visible here:
  - `splitKillBlock`
  - `splitBlockForLoop`
  - `emitGWSMemViolTestLoop`
  - `emitIndirectSrc`
  - `emitIndirectDst`
  - `expand64BitScalarArithmetic`
  - `expand64BitV_CNDMASK`
  - `lowerWaveReduce` begins but chunk ends mid-implementation.

**Dependencies:** This code depends on AMDGPU backend classes and generated register/instruction definitions: `GCNSubtarget`, `SIInstrInfo`, `SIRegisterInfo`, `SIMachineFunctionInfo`, `AMDGPUFunctionArgInfo`, `AMDGPUAS`, `AMDGPUISD`, `AMDGPU::` register/opcode constants, and intrinsic tables such as `AMDGPU::lookupRsrcIntrinsic`. It also uses LLVM SelectionDAG, calling convention, machine function, memory operand, IR intrinsic, and diagnostic infrastructure.

**Integration role:** This is a core bridge between LLVM IR/SelectionDAG and AMDGPU machine code. It declares what DAG operations are legal or need custom lowering for the SI/GCN target, maps ABI values to physical SGPR/VGPR inputs, models target memory effects for intrinsics, validates addressing modes, and emits target-specific DAG or machine-node sequences for calls, returns, stack operations, floating-point environment access, and special pseudo expansion.

**Risks and sharp edges:**
- The constructor contains many feature-gated legality rules; small changes can affect legalization globally across scalar/vector, f16/bf16/f32/f64, atomics, intrinsics, and memory ops.
- ABI handling is tightly coupled to calling conventions, register allocation order, preloaded kernel args, architected SGPRs, packed workitem IDs, and hidden kernel arguments.
- Memory intrinsic modeling is manually maintained and must match intrinsic argument layouts, volatility/cache-policy operands, address spaces, and memory widths.
- Misaligned memory access legality is hardware-generation and address-space sensitive; incorrect answers can cause invalid code or missed vectorization.
- Tail-call eligibility depends on divergence, preserved masks, stack argument area size, CSR matching, and SGPR/VGPR placement.
- Several comments identify known FIXME/TODO areas: inconsistent 16-bit ABI handling, flat/global addressing assumptions, vector legalization hacks, and incomplete strict bf16 handling.
- The visible chunk ends inside `lowerWaveReduce`, so the DPP reduction path is only partially visible.

**Study notes:**
- Start with `SITargetLowering::SITargetLowering`; it is the map of what SelectionDAG may emit directly versus what later hooks must lower.
- For ABI behavior, trace `LowerFormalArguments` alongside the allocation helpers; many implicit kernel/shader values are not ordinary IR arguments.
- For memory correctness, study `getTgtMemIntrinsic`, `isLegalAddressingMode`, and `allowsMisalignedMemoryAccessesImpl` together.
- For call behavior, `passSpecialInputs`, `isEligibleForTailCallOptimization`, and `LowerCall` explain how fixed ABI, chain calls, scratch resource passing, and convergence glue are represented.
- For machine pseudo expansion, the indirect-indexing helpers show how divergent VGPR indices force loop insertion and EXEC manipulation.
