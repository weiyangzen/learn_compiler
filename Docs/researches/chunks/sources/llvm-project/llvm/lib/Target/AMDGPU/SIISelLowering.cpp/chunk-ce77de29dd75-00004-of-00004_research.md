## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIISelLowering.cpp`

This chunk covers AMDGPU SelectionDAG/IR lowering decisions around atomics, register class selection, uniformity handling, memory metadata propagation, and custom IR expansion for flat/private/shared/global atomic operations.

Important symbols and behavior:

- `SITargetLowering::shouldExpandAtomicLoadInIR` / `shouldExpandAtomicStoreInIR`
  - Expand atomic loads/stores only for `AMDGPUAS::PRIVATE_ADDRESS`.
  - Uses `getPrivateAtomicExpansionKind(*getSubtarget())`; otherwise leaves atomics legal.

- `SITargetLowering::shouldExpandAtomicCmpXchgInIR`
  - Private address-space cmpxchg uses private atomic expansion.
  - Flat cmpxchg normally remains hardware-lowered unless `flatInstrMayAccessPrivate(CmpX)` and the value type is 64-bit.
  - 64-bit flat atomics that may alias private memory get `AtomicExpansionKind::CustomExpand`.

- Atomic RMW handling visible at the start of the chunk
  - Floating-point `FAdd`, `FMin`, and `FMax` legality depends heavily on address space, type, use of return value, and subtarget feature predicates.
  - Uses `AtomicExpansionKind::None`, `CmpXChg`, or `CustomExpand`.
  - `ReportUnsafeHWInst(...)` gates direct hardware instruction use, apparently tracking unsafe hardware atomic cases.
  - LDS/local float and double `fmin/fmax` are treated as directly supported; unsupported cases fall back to cmpxchg expansion.

- `SITargetLowering::getRegClassFor`
  - Chooses SGPR/VGPR/AGPR-compatible register classes based on divergence.
  - Uniform `VReg_1` maps to scalar registers, with wave32/wave64 affecting SGPR width.
  - Divergent values in SGPR classes move to AV classes on GFX90A, otherwise VGPR equivalents.

- `hasCFUser` and `requiresUniformRegister`
  - Detects uses of control-flow mask values by AMDGPU control-flow intrinsics such as `amdgcn_if`, `amdgcn_else`, `amdgcn_loop`, and `amdgcn_end_cf`.
  - Also treats inline asm outputs constrained to SGPR classes as requiring uniform registers.
  - The comments flag this as a workaround around uniformity/divergence analysis limitations.

- `isReassocProfitable`
  - DAG version favors reassociation when it preserves uniformity or helps form base-plus-offset memory access patterns.
  - MachineRegisterInfo version currently only checks `MRI.hasOneNonDBGUse(N0)` and has a FIXME for regbank handling.

- `getTargetMMOFlags`
  - Converts LLVM IR metadata into `MachineMemOperand` flags:
    - `"amdgpu.noclobber"` -> `MONoClobber`
    - `"amdgpu.last.use"` -> `MOLastUse`

- `emitExpandAtomicAddrSpacePredicate`
  - Core custom IR expansion for atomics whose flat pointer may refer to private memory, and for full flat emulation of some floating atomic RMWs.
  - Splits the original block and creates:
    - `atomicrmw.shared`
    - `atomicrmw.check.private`
    - `atomicrmw.private`
    - `atomicrmw.global`
    - `atomicrmw.phi`
    - `atomicrmw.end`
  - Emits runtime checks using:
    - `llvm.amdgcn.is.shared`
    - `llvm.amdgcn.is.private`
  - Private path lowers atomic RMW into ordinary aligned load/compute/store, or cmpxchg into load/compare/store-like value construction via `buildCmpXchgValue`.
  - Shared/global paths clone or move the original atomic, with address-space casts to LDS/global as needed.
  - For partial expansion, it attaches `MD_noalias_addrspace` metadata excluding private address space to avoid re-expansion.

- `convertScratchAtomicToFlatAtomic`
  - Converts private-address-space atomic pointer operands to flat pointers with a pointer cast named `"scratch.ascast"`.
  - Used by atomic RMW, cmpxchg, load, and store expansion paths.

- `emitExpandAtomicRMW`
  - Private atomics are converted to flat atomics.
  - Canonicalizes idempotent zero-valued `Sub`, `Or`, and `Xor` atomics into `Add 0`.
  - Only flat-address-space RMWs proceed to address-space predicate expansion.

- `emitExpandAtomicCmpXchg`
  - Private cmpxchg converts to flat.
  - Other cases use `emitExpandAtomicAddrSpacePredicate`.

- `emitExpandAtomicLoad` / `emitExpandAtomicStore`
  - Only support private-to-flat conversion.
  - Non-private expansion reaches `llvm_unreachable`.

- `lowerIdempotentRMWIntoFencedLoad`
  - Replaces an idempotent atomic RMW with an atomic load when ordering is not release-or-stronger.
  - Preserves ordering, sync scope, metadata, and name.
  - Avoids release semantics because removing the store side could skip required cache flushing.

Key dependencies visible in this chunk:

- LLVM IR classes: `AtomicRMWInst`, `AtomicCmpXchgInst`, `LoadInst`, `StoreInst`, `IRBuilder`, `BasicBlock`, `PHINode`, `Instruction`, `CallInst`, `InlineAsm`.
- AMDGPU address-space constants: `AMDGPUAS::PRIVATE_ADDRESS`, `FLAT_ADDRESS`, `LOCAL_ADDRESS`, `GLOBAL_ADDRESS`, `BUFFER_FAT_POINTER`.
- AMDGPU subtarget feature predicates such as `hasAtomicFaddRtnInsts`, `hasFlatAtomicFaddF32Inst`, `hasLDSFPAtomicAddF32`, `hasAtomicFMinFMaxF32FlatInsts`, and related global/flat f64/f32 feature checks.
- AMDGPU register classes and register utilities: `AMDGPU::VReg_1RegClass`, `SReg_32RegClass`, `SReg_64RegClass`, `SIRegisterInfo`.
- LLVM intrinsics: `amdgcn_is_shared`, `amdgcn_is_private`, and AMDGPU control-flow intrinsics.

Integration role:

This code sits at the boundary between LLVM IR atomic semantics and AMDGPU hardware/legalization constraints. It decides whether atomics can become native target instructions, need cmpxchg expansion, need private-memory conversion, or require custom runtime address-space dispatch. It also feeds later machine lowering by selecting scalar/vector register classes, preserving memory operand metadata, and tagging rewritten flat atomics to prevent repeated expansion.

Risks and sharp edges:

- Atomic legality is highly subtarget-specific; incorrect feature predicates could silently select unsupported or unsafe hardware atomics.
- `emitExpandAtomicAddrSpacePredicate` mutates CFG and moves/clones the original atomic instruction, so PHI construction, use replacement, and metadata handling are correctness-sensitive.
- The private path implements atomics as non-atomic load/compute/store because private memory is per-work-item; this relies on the address-space classification being correct.
- The TODO notes that metadata unioning is incomplete when setting `MD_noalias_addrspace`.
- Inline asm uniform-register detection is explicitly approximate and may over-classify mixed SGPR/VGPR outputs.
- `hasCFUser` assumes mask values are not cast and filters by integer bit width equal to wave size, which may miss transformed values.
- The machine-level reassociation profitability function is intentionally incomplete for register banks.

Study notes:

- Read this chunk alongside AMDGPU address-space rules: private, local/LDS, global, flat, and buffer-fat-pointer behavior drive most decisions.
- Track atomic lowering by asking three questions: address space, operation/type, and whether the return value is used.
- `CustomExpand` here means LLVM IR is rewritten before normal target lowering, not merely that a later machine pseudo is selected.
- The flat atomic expansion is mainly a runtime dispatch problem: detect shared/private/global, then emit the address-space-specific operation that is legal for the target.
