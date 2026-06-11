## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULegalizerInfo.cpp` (chunk 1/2)

- **Purpose:** Implements AMDGPU’s `LegalizerInfo` for LLVM GlobalISel. This chunk does two main jobs: it declares legality predicates/mutations for AMDGPU register and memory forms, then defines a large set of custom legalization routines that rewrite generic MIR ops into AMDGPU-compatible forms.

- **Important symbols/configuration:**
  - `EnableNewLegality`: hidden `cl::opt<bool>` gating older selection-pattern-compatible legality vs newer desired legality.
  - `MaxRegisterSize = 1024`: central ceiling for scalar/vector register legalization.
  - Helper predicates/mutations such as `isSmallOddVector`, `moreEltsToNext32Bit`, `bitcastToRegisterType`, `isRegisterType`, `isRegisterClassType`, `isLoadStoreLegal`, `shouldWidenLoad`.
  - Large canonical `LLT` constants (`S32`, `V2S16`, `V4S32`, etc.) and legal type lists (`AllScalarTypes`, `AllS32Vectors`, `AllVectors`).
  - `AMDGPULegalizerInfo::AMDGPULegalizerInfo(...)`: the core rule table builder using `getActionDefinitionsBuilder(...)`.
  - `legalizeCustom(...)`: dispatch table for hand-written legalization.
  - Notable custom helpers in this chunk: buffer resource casting (`castBufferRsrc*`), addrspace casts, global value lowering, load/store rewriting, FP math legalization, div/rem lowering, wide multiply expansion, preloaded-argument loading, buffer/image intrinsic rewriting.

- **Dependencies visible here:**
  - AMDGPU target internals: `GCNSubtarget`, `SIRegisterInfo`, `SIMachineFunctionInfo`, `SITargetLowering`, AMDGPU address-space constants, AMDGPU intrinsics/opcodes.
  - GlobalISel infrastructure: `LegalizerHelper`, `MachineIRBuilder`, `MachineRegisterInfo`, `LegalityQuery`, `LegalizeActions`, `LegalizeMutations`.
  - Memory/instruction metadata: `MachineMemOperand`, pointer info, atomic ordering, fast-math flags.
  - This file is tightly coupled to subtarget feature probes like `has16BitInsts`, `hasVOP3PInsts`, `hasMad64_32`, `hasFlatAddressSpace`, `hasFractBug`, `hasFastFMAF32`, `hasClusters`.

- **Integration role:**
  - Sits between generic MIR generation and AMDGPU instruction selection/regbanking.
  - Encodes which generic ops are legal as-is, which should be widened/narrowed/scalarized/bitcast/lowered, and which need target-specific custom expansion.
  - Bridges generic pointer/address-space semantics into AMDGPU-specific encodings, especially flat/local/private/constant/buffer-resource handling.
  - Handles ABI-sensitive inputs such as kernarg pointers, workgroup/workitem IDs, implicit arguments, queue/aperture registers, LDS globals, and buffer/image operand packing.

- **Notable behavior in this chunk:**
  - Load/store legality is highly address-space- and alignment-dependent, with explicit handling for extending/truncating accesses, odd-width accesses, 96-bit ops, and buffer-resource pointer hacks.
  - Buffer resource pointers in address space 8 are deliberately rewritten between pointer-ish forms and `v4i32`/`s128`-like forms because selector/regclass support is incomplete.
  - Many FP ops are custom-lowered with denormal handling and subtarget-specific approximations: `fdiv`, `fsqrt`, `flog*`, `fexp*`, `fpow`, `ffloor`, `froundeven`, `ffrexp`.
  - Integer `div/rem` and wide `mul` are expanded into AMDGPU-friendly multi-instruction sequences rather than relying on generic lowering.
  - `G_ADDRSPACE_CAST` is especially target-specific, with explicit flat/local/private aperture logic and globally addressable scratch handling.

- **Risks / maintenance hotspots:**
  - Very feature-flag-driven: behavior changes materially with subtarget capabilities, so regressions can be architecture-specific.
  - Several comments call out hacks/workarounds, especially around SelectionDAG compatibility, buffer resources, load/store bitcasts, and image/register layouts.
  - FP custom lowering is sensitive to denorm mode, IEEE mode, and fast-math flags; mistakes here can become silent numerical miscompiles.
  - Custom memory legalization rewrites MMOs/types/alignments directly; subtle bugs here can affect correctness, aliasing, or codegen legality.
  - `legalizeCustom` is a large manual dispatch surface; adding new generic op support requires keeping rule-table legality and custom code in sync.

- **Study notes:**
  - Read this file in two passes: first the constructor rule table, then the custom legalization bodies for the ops marked `.custom()`/`.customFor()`.
  - Track three recurring themes: register-class legality, address-space semantics, and denorm/fast-math behavior.
  - When debugging a legalization issue, start from the generic opcode’s builder entry in the constructor, then jump to the corresponding `legalize*` function if marked custom.
  - For memory issues, focus on `isLoadStoreSizeLegal`, `shouldBitcastLoadStoreType`, `legalizeLoad`, `legalizeStore`, and buffer/image helper paths.
  - This is only chunk 1/2, so image-intrinsic handling and any remaining custom logic past the visible cutoff are incomplete from this view.
