## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVInstructionSelector.cpp`

This chunk implements most of the SPIR-V GlobalISel instruction selector: it converts generic machine IR opcodes and SPIR-V LLVM intrinsics into SPIR-V MachineInstr opcodes, assigns SPIR-V ID-like register types, folds/removes dead instructions, and emits target-specific lowering sequences where TableGen patterns are insufficient.

Important symbols and structures:
- `SPIRVInstructionSelector`: target `InstructionSelector` subclass holding `STI`, `TII`, `TRI`, `RBI`, `SPIRVGlobalRegistry &GR`, and current `MachineRegisterInfo *MRI`.
- `spvSelect(...)`: central dispatcher from generic opcodes such as `G_LOAD`, `G_STORE`, `G_ICMP`, `G_FCMP`, `G_BITREVERSE`, `G_BUILD_VECTOR`, atomics, fences, branches, and intrinsics into SPIR-V-specific selection helpers.
- `selectIntrinsic(...)`: large intrinsic dispatcher for `llvm.spv.*` intrinsics, HLSL/Vulkan resource operations, subgroup/wave ops, image sampling/query/write, barriers, dot products, derivatives, masked gather/scatter, and metadata/control-flow pseudos.
- Helper structs `ImageOperands` and `SplitParts` model optional image operands and 64-bit lane splitting.
- Utility helpers build constants, zero/one values, memory operands, SPIR-V type IDs, resource pointers, copies, spec constant wrappers, and NonUniform decorations.

Dependencies are tightly coupled to LLVM CodeGen and the SPIR-V backend:
- GlobalISel infrastructure: `InstructionSelector`, `MachineIRBuilder`, `MachineRegisterInfo`, `MachineInstrBuilder`, generated `SPIRVGenGlobalISel.inc`.
- SPIR-V backend registries and descriptors: `SPIRVGlobalRegistry`, `SPIRVInstrInfo`, `SPIRVRegisterInfo`, `SPIRVSubtarget`, `SPIRVBaseInfo`.
- LLVM IR metadata/types/constants: `Intrinsic::ID`, `APFloat`, `APInt`, `TargetExtType`, `DiagnosticInfoUnsupported`.
- Subtarget capability checks drive legality: SPIR-V version, shader vs non-shader mode, Vulkan OS, extended instruction sets, and extensions such as `SPV_KHR_fma`, `SPV_KHR_integer_dot_product`, `SPV_INTEL_masked_gather_scatter`, `SPV_INTEL_variable_length_array`, `SPV_EXT_demote_to_helper_invocation`.

Integration role:
- `setupMF` installs the current function into `GR`.
- `resetVRegsType` normalizes virtual register LLTs to SPIR-V ID-sized types and syncs `ASSIGN_TYPE` register classes before selection.
- `select` performs dead-instruction pruning, handles already-selected SPIR-V instructions, folds/removes `ASSIGN_TYPE`, delegates simple cases to generated `selectImpl`, and otherwise calls `spvSelect`.
- Many emitted instructions immediately call `constrainAllUses(TII, TRI, RBI)`, making register class consistency central to correctness.
- The global registry is not just a cache; it is used for type lookup, constant/global reuse, name/decorate emission, resource binding globals, and invalidation when instructions are erased.

Notable lowering behavior:
- Generic math often maps to `OpExtInst` in `OpenCL.std` or `GLSL.std.450`, with fallback ordering determined by `STI.canUseExtInstSet`.
- Atomics derive scope and memory semantics from LLVM memory operands and storage class.
- Loads/stores special-case resource image pointers and typed buffers, producing `OpImageRead`, `OpImageFetch`, or `OpImageWrite`.
- Image sampling builds `OpSampledImage` and selects implicit/explicit LOD and Dref opcodes based on `ImageOperands`.
- Vector construction chooses `OpConstantComposite` if all operands are constants, otherwise `OpCompositeConstruct`.
- Several 8/16/64-bit operations are expanded to legal 32-bit SPIR-V forms for Vulkan/shader restrictions, especially popcount, bitreverse, and first-bit operations.
- Boolean integer conversions use `OpSelect`; integer-to-bool truncation uses bitwise-and-one plus compare-not-zero.
- Resource non-uniform indexing emits `NonUniformEXT` and recursively decorates result users.

Risks and sharp edges:
- Several side-effect and dead-code decisions are hand-maintained lists (`intrinsicHasSideEffects`, `isOpcodeWithNoSideEffects`); comments explicitly warn they can be missed when adding intrinsics.
- Many paths use `assert`, `report_fatal_error`, or assume operand layouts for intrinsics; malformed or newly changed intrinsic signatures can fail hard.
- Some image handle loading comments acknowledge known invalid-code risks when loads are in different basic blocks.
- Capability checks are uneven: some unsupported cases diagnose, some return `false`, and some silently fall back to copies or no-ops.
- SPIR-V validity depends on subtle type and storage-class matching, especially pointer casts, access chains, image result widening, and spec constants.
- The chunk ends mid-function in `selectFirstBitHigh`, so first-bit lowering is only partially visible.

Study notes:
- Start with `select` and `spvSelect` to understand the control flow from generic MachineInstr to SPIR-V opcode.
- Then study `selectIntrinsic`; it is the main map between LLVM SPIR-V intrinsics and backend emission.
- Track how every helper uses `GR.getSPIRVTypeForVReg`, `GR.getSPIRVTypeID`, and `createVirtualRegister`; type registry state is the backbone of this file.
- Pay special attention to capability-dependent branches because the same IR can lower differently for Vulkan, OpenCL-style logical SPIR-V, physical SPIR-V, shader mode, and extension availability.
