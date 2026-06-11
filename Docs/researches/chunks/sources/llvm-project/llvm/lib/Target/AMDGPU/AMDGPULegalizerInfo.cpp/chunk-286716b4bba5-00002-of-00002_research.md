## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULegalizerInfo.cpp`

This chunk is AMDGPU GlobalISel legalization logic for target-specific intrinsics and pseudo-instructions. It rewrites generic AMDGPU intrinsics into AMDGPU-specific generic machine opcodes, fixes operand layouts, adds memory operands, handles subtarget feature gates, and inserts legalization glue such as packing, truncation, bitcasts, unmerges, and control-flow pseudos.

Important symbols and behavior:

- Image intrinsic legalization, shown from the middle of a larger function, handles D16/A16/G16 image forms, TFE returns, atomics, stores, gather/load dmask behavior, NSA/partial-NSA address layout, packed 16-bit operands, and result repacking.
- Subtarget feature checks drive legality and encoding choices:
  - `ST.hasG16()`, `ST.hasA16()`
  - `ST.hasNSAEncoding()`, `ST.hasPartialNSAEncoding()`
  - `ST.getNSAMaxSize(...)`, `ST.getNSAThreshold(MF)`
  - `ST.hasUnpackedD16VMem()`
- Image legalization rewrites opcodes to:
  - `G_AMDGPU_INTRIN_IMAGE_LOAD`
  - `G_AMDGPU_INTRIN_IMAGE_LOAD_D16`
  - `G_AMDGPU_INTRIN_IMAGE_LOAD_NORET`
  - `G_AMDGPU_INTRIN_IMAGE_STORE`
  - `G_AMDGPU_INTRIN_IMAGE_STORE_D16`
- `legalizeSBufferLoad` lowers `amdgcn_s_buffer_load` to scalar buffer load pseudos, including subword scalar loads when supported. It also synthesizes a `MachineMemOperand`, handles buffer resource casting, bitcasts unusual load/store types, and widens non-power-of-two result sizes.
- `legalizeSBufferPrefetch` replaces the intrinsic with `G_AMDGPU_S_BUFFER_PREFETCH` and casts the resource argument to `v4i32`.
- Trap handling is split across:
  - `legalizeTrap`
  - `legalizeTrapEndpgm`
  - `legalizeTrapHsaQueuePtr`
  - `legalizeTrapHsa`
  - `legalizeDebugTrap`
- Trap legalization chooses between `S_ENDPGM`, `S_TRAP`, simulated traps, and queue-pointer setup depending on trap ABI, code object version, and subtarget features.
- BVH ray intersection intrinsics are lowered by:
  - `legalizeBVHIntersectRayIntrinsic`
  - `legalizeBVHDualOrBVH8IntersectRayIntrinsic`
- BVH legalization computes concrete MIMG opcodes with `AMDGPU::getMIMGOpcode`, packs ray data differently for GFX10/GFX11/GFX12, A16/non-A16, NSA/non-NSA, and 32-bit/64-bit node pointers.
- `legalizeStackSave` lowers stack save to `G_AMDGPU_WAVE_ADDRESS`.
- `legalizeWaveID` extracts wave ID from `TTMP8[29:25]` using `buildUbfx`, gated by architected SGPR support.
- `legalizeConstHwRegRead` emits `S_GETREG_B32_const` with encoded hardware-register fields.
- `legalizeGetFPEnv` / `legalizeSetFPEnv` read and write mode/trap floating-point environment state using `amdgcn_s_getreg` / `amdgcn_s_setreg`.

The central dispatcher is `legalizeIntrinsic`. It switches on LLVM intrinsic IDs and routes to specialized helpers for AMDGPU control flow, preloaded kernel arguments, workgroup/workitem IDs, buffer operations, atomics, lane operations, BVH operations, traps, cooperative atomics, AV loads/stores, load monitors, and image intrinsics.

Dependencies visible in the chunk include LLVM GlobalISel classes such as `LegalizerHelper`, `MachineIRBuilder`, `MachineRegisterInfo`, `MachineInstr`, `MachineMemOperand`, `LLT`, `Register`, and AMDGPU-specific target interfaces such as `GCNSubtarget`, `SIMachineFunctionInfo`, `SITargetLowering`, `SIRegisterInfo`, `AMDGPUFunctionArgInfo`, `AMDGPU::ImageDimIntrinsicInfo`, and AMDGPU opcode/enumeration namespaces.

Integration role:

- This file is a target legalization bridge between IR-translated generic intrinsics and later AMDGPU instruction selection.
- It normalizes operand types and layouts so selector patterns and AMDGPU pseudo opcodes can consume them.
- It also enforces hardware feature constraints early, returning `false` or diagnosing unsupported intrinsics where the subtarget cannot encode the requested operation.
- Several paths preserve or synthesize memory metadata with `cloneMemRefs`, `addMemOperand`, or IRTranslator-provided mem operands.

Risks and sharp edges:

- Many operand indexes are hard-coded, so intrinsic signature changes can silently break legalization.
- Several paths depend on exact LLT shapes, especially D16 image returns, TFE results, BVH packed lanes, and SWMMAC index operands.
- Image legalization contains many interacting feature gates: A16/G16, packed atomics, D16, TFE, NSA, partial NSA, and unpacked D16 VMEM.
- Some TODO/FIXME comments indicate known fragility:
  - intrinsic memory operands are synthesized because definitions are not ideal;
  - tablegen match combiners cannot yet match some intrinsic patterns;
  - image D16/TFE repacking could be improved;
  - atomic vector support is intentionally limited.
- Unsupported subtargets are sometimes diagnosed and return `false`; other cases simply return `false`, relying on surrounding legalization failure handling.

Study notes:

- Read this chunk as legalization, not final instruction selection. Many emitted opcodes are AMDGPU generic pseudos.
- Track `MI` mutations carefully: common operations are `setDesc`, `removeOperand`, operand register replacement, adding immediates, cloning mem refs, and erasing the original intrinsic.
- For image operations, first understand `DMask`, `IsA16`, `IsG16`, `IsD16`, `IsTFE`, and `UseNSA`; most control flow follows from those flags.
- For trap legalization, note the ABI split: non-HSA or disabled trap handler uses `S_ENDPGM`; HSA paths use `S_TRAP`, sometimes with queue pointer setup.
- For BVH intrinsics, the key is operand packing: the same semantic inputs are rearranged into hardware-specific MIMG operand layouts.
