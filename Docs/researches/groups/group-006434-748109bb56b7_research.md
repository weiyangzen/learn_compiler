## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUISelLowering.cpp`
Purpose: core SelectionDAG lowering/combining implementation for the shared AMDGPU backend `TargetLowering`. It defines legalization policy in the constructor, custom lowers unsupported/legalized IR/DAG ops into AMDGPU-specific DAG nodes, and adds AMDGPU-specific DAG combines, known-bits reasoning, and calling-convention handling.

Important symbols/configuration:
- `AMDGPUBypassSlowDiv`: command-line knob enabling `addBypassSlowDiv(64, 32)` to avoid huge 64-bit divide expansion for dynamic 32-bit-like values.
- Constructor: the dominant configuration point. It marks many loads/stores/atomics as `Promote`, `Expand`, `Legal`, or `Custom`; enables DAG combines; sets memcpy/memset lowering behavior; sets atomic/div/FP width limits; and tunes scheduler/alias-depth heuristics.
- Lowering entrypoints: `LowerOperation`, `ReplaceNodeResults`, `LowerCall`, `LowerReturn`, `LowerDYNAMIC_STACKALLOC`, `LowerGlobalAddress`.
- Math lowering: `LowerFLOG2`, `LowerFLOGCommon`, `lowerFEXP`, `lowerFEXPF64`, `LowerFCEIL`, `LowerFTRUNC`, `LowerFROUND`, `LowerFFLOOR`, `LowerFRINT`, `LowerFNEARBYINT`.
- Integer/division lowering: `LowerUDIVREM`, `LowerSDIVREM`, `LowerDIVREM24`, `LowerUDIVREM64`, `LowerINT_TO_FP32/64`, `LowerFP_TO_INT64`, `LowerFP_TO_FP16`, `LowerF64ToF16Safe`.
- Vector/legalization helpers: `LowerCONCAT_VECTORS`, `LowerEXTRACT_SUBVECTOR`, `SplitVectorLoad/Store`, `WidenOrSplitVectorLoad`, `split64BitValue`, `splitVector`.
- DAG combine hooks: `PerformDAGCombine` plus targeted helpers like `performMulCombine`, `performSelectCombine`, `performFNegCombine`, `performLoadCombine`, `performStoreCombine`.

Dependencies:
- Backend-specific state/types: `AMDGPUSubtarget`, `AMDGPUMachineFunctionInfo`, `SIMachineFunctionInfo`, `AMDGPUInstrInfo`, `AMDGPUSelectionDAGInfo`, `AMDGPUISD::*`, `AMDGPUAS::*`.
- LLVM lowering/analysis infrastructure: `TargetLowering`, `SelectionDAG`, `KnownBits`, `GISelValueTracking`, `CCState`, `MachineFrameInfo`, `MachineMemOperand`.
- ABI/calling-convention tables: `AMDGPUGenCallingConv.inc`.
- AMDGPU intrinsics and diagnostics: `IntrinsicsAMDGPU.h`, `DiagnosticInfoUnsupported`.

Integration role:
- This is the shared lowering layer used by AMDGPU targets before target-specific subclasses add post-isel behavior.
- It translates generic LLVM DAG operations into AMDGPU-friendly forms and encodes target profitability rules: source modifiers, 24-bit multiplies, scalar vs vector memory behavior, LDS/global-address handling, denormal-sensitive transcendental lowering, and AMDGPU calling conventions.
- It also participates in post-legalization reasoning via `computeKnownBitsForTargetNode`, `ComputeNumSignBitsForTargetNode`, `isKnownNeverNaNForTargetNode`, and GlobalISel sign-bit tracking.

Risks:
- Very table-driven/manual constructor setup: legality changes are easy to miss or make inconsistent across load/store/atomic/vector forms.
- Fast-math/denormal/NaN behavior is subtle; many transforms are guarded by flags or subtarget modes, so regressions can be numerical rather than structural.
- Division and conversion paths contain multiple architecture splits (`GCN` vs `r600`, legal `f16`, fast FMA, denorm mode); test coverage needs to hit those branches.
- Unsupported behaviors degrade to diagnostics plus poison/traps (`LowerCall`, non-kernel LDS globals, dynamic alloca), which is safe for compile-time signaling but easy to overlook in control-flow review.
- Visible maintenance smell: some repeated/manual entries and at least one duplicate-looking trunc-store setup (`v16i64` to `v16i8` appears twice), suggesting this file is prone to drift.

Study notes:
- Start with the constructor; it defines what reaches custom lowering versus generic legalization.
- Then trace `LowerOperation` and `PerformDAGCombine`; those are the two main dispatch hubs.
- For ABI work, read `analyzeFormalArgumentsCompute`, `CCAssignFnForCall/Return`, and stack/live-in helpers together.
- For math behavior, read the denormal helpers (`needsDenormHandlingF32`, `getScaledLogInput`, `getIsFinite`) before the log/exp lowerers.
- For codegen-quality tuning, the most backend-specific profitability logic lives in select/fneg/mul/shift combines.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUISelLowering.h`
Purpose: declaration of the shared AMDGPU `TargetLowering` subclass. It defines the lowering/combine API surface, the helper taxonomy used by the `.cpp`, and the override points expected by generic LLVM DAG/GlobalISel infrastructure and AMDGPU subclasses.

Important symbols/configuration:
- `class AMDGPUTargetLowering : public TargetLowering`: central interface object for AMDGPU DAG lowering.
- `const AMDGPUSubtarget *Subtarget`: per-instance subtarget handle used throughout legality/profitability decisions.
- Static helpers `numBitsUnsigned` / `numBitsSigned`: shared bit-width queries used by multiply/divide combines.
- Large protected helper families mirror the implementation:
  - vector/legalization: `LowerEXTRACT_SUBVECTOR`, `LowerCONCAT_VECTORS`, `SplitVectorLoad/Store`, `WidenOrSplitVectorLoad`
  - FP math: `LowerFLOG2`, `LowerFLOGCommon`, `lowerFEXP*`, `LowerFTRUNC`, `LowerFROUND`, `LowerF64ToF16Safe`
  - int/FP conversion: `LowerINT_TO_FP32/64`, `LowerFP_TO_INT64`, `LowerFP_TO_INT_SAT`
  - DAG combine helpers: `perform*Combine`, `foldFreeOpFromSelect`, `getConstantNegateCost`
  - ABI/input helpers: `analyzeFormalArgumentsCompute`, `CreateLiveInRegister`, `loadStackInputValue`, `loadInputValue`
- Public override surface includes `LowerOperation`, `PerformDAGCombine`, `ReplaceNodeResults`, known-bits/sign-bits hooks, NaN/undef reasoning hooks, atomics policy, calling-convention selection, and reciprocal/sqrt estimate hooks.
- `ImplicitParameter` enum plus `getImplicitParameterOffset(...)`: explicit API for kernel implicit-arg layout.
- `virtual SDNode *PostISelFolding(...) const = 0;`: subclass-required post-instruction-selection fold hook.

Dependencies:
- Directly depends on LLVM lowering interfaces: `CallingConvLower.h`, `TargetLowering.h`.
- Forward-declares AMDGPU-specific collaborators: `AMDGPUMachineFunctionInfo`, `AMDGPUSubtarget`, `ArgDescriptor`.
- The signatures show coupling to SelectionDAG, MachineInstr/MRI, KnownBits, denormal/NaN reasoning, and calling-convention machinery.

Integration role:
- Serves as the contract between generic LLVM lowering and AMDGPU-specific lowering logic implemented in the `.cpp`.
- Also serves as the base class that concrete AMDGPU backends extend, chiefly via `PostISelFolding` and potentially `LowerGlobalAddress`.
- Encodes which target hooks AMDGPU actively customizes: legality, profitability, DAG combines, ABI lowering, atomic casting policy, and target reasoning for demanded bits/sign bits/NaN.

Risks:
- The API surface is broad and tightly coupled to LLVM internals; small signature/semantic changes in LLVM lowering infrastructure can ripple widely here.
- Many helpers are declared `protected` and interdependent, so invariants live mostly in implementation rather than type structure.
- The header exposes several target-specific reasoning hooks (`isKnownNeverNaNForTargetNode`, `canCreateUndefOrPoisonForTargetNode`, sign-bit/known-bit hooks) where subtle mismatches with `.cpp` behavior would silently affect optimizations.

Study notes:
- Treat this file as a map of the `.cpp`: helper names are grouped by concern and make the implementation easier to navigate.
- The most important architectural points are the override set, `ImplicitParameter` layout helpers, and the required subclass hook `PostISelFolding`.
- When reading behavior in the implementation, check whether the helper is part of generic lowering entrypoints, DAG combine callbacks, or target-analysis hooks; this header makes that separation clear.
