## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIISelLowering.cpp`

This chunk implements substantial AMDGPU SelectionDAG and MachineInstr custom lowering for Southern Islands/GCN targets. It translates AMDGPU pseudo instructions, LLVM IR intrinsics, vector operations, address-space casts, image/buffer memory operations, barriers, traps, and target-specific arithmetic into legal machine DAG nodes or machine instructions.

Important symbols and entry points include `SITargetLowering::EmitInstrWithCustomInserter`, `LowerOperation`, `ReplaceNodeResults`, `LowerINTRINSIC_WO_CHAIN`, `LowerINTRINSIC_W_CHAIN`, `LowerINTRINSIC_VOID`, `LowerGlobalAddress`, `lowerImage`, `lowerADDRSPACECAST`, vector lowering helpers, and buffer/image load-store helpers. `EmitInstrWithCustomInserter` handles many AMDGPU pseudos: wave reductions, scalar/vector 64-bit add/sub expansion, carry pseudos, indirect source/destination pseudos, traps, whole-wave returns, `SI_INIT_M0`, GWS handling, `S_SETREG_B32` optimization, and call/endpgm rewrites.

Configuration is heavily driven by `GCNSubtarget` feature predicates: wave32/wave64 behavior, GFX generation checks, D16 image support, G16/A16, NSA/partial NSA encodings, scalar subword loads, 64-bit literals, globally addressable scratch, trap handler ABI, clusters, architected SGPRs, LDS/VMEM-to-LDS capabilities, and GFX-specific bugs. Cache-policy validation uses `AMDGPU::CPol` masks that differ pre/post GFX12. Code object version 5 changes some implicit arguments from SGPR preload to kernarg loads.

Dependencies are LLVM CodeGen infrastructure (`SelectionDAG`, `SDValue`, `MachineInstr`, `MachineBasicBlock`, `MachineFunction`, `MachineRegisterInfo`, `MachineMemOperand`) and AMDGPU backend metadata/tables (`AMDGPUISD`, `AMDGPU::getMIMGOpcode`, `ImageDimIntrinsicInfo`, `MIMGBaseOpcodeInfo`, `MIMGDimInfo`, register classes, instruction opcodes, address-space constants). The lowering also depends on target ABI conventions such as HSA kernarg layout, queue pointer availability, return address live-ins, `M0`, `EXEC`, `VCC`, SGPR/VGPR classes, LDS static/dynamic sizing, and relocation/fixup policy.

The integration role is central: this file bridges generic LLVM operations and AMDGPU-specific instruction selection. It prevents generic legalizers from producing poor code for vectors, memory intrinsics, lane operations, and address-space casts, while also encoding target ABI rules before instruction selection and post-isel pseudo expansion. Memory lowering constructs precise `MachineMemOperand`s and intrinsic nodes so later passes such as instruction selection, memory legalization, shrink, CSE, and register allocation can choose correct encodings.

Notable lowering behavior:
- Wave reductions are expanded into DPP/swizzle/permute/readlane sequences, including special handling for 32-bit vs 64-bit values, wave32 vs wave64, and fsub/f64 negation.
- Vector ops are frequently split into halves or 2-element chunks to avoid full scalarization and stack-based legalization.
- `lowerLaneOp` rewrites lane intrinsics by widening sub-32-bit values, splitting large values, unrolling vectors, preserving convergence glue, and using DPALU-DPP constraints where available.
- `lowerImage` validates image intrinsic argument types, packs 16-bit gradients/coordinates, chooses NSA/default/partial NSA encodings, adjusts D16/TFE return types, and picks generation-specific MIMG opcodes.
- Buffer lowering handles raw/struct/tbuffer variants, byte/short widening or truncation, TFE returns, divergent scalar-buffer offsets via MUBUF, and GFX1250 offset safety checks.
- Address-space casts explicitly implement flat/local/private conversions, null preservation, aperture lookup, globally addressable scratch arithmetic, and constant-address 32-bit expansion/truncation.
- Trap/debugtrap lowering depends on HSA trap handler ABI and known hardware bugs.
- Global address lowering chooses LDS absolute handling, PAL/Mesa absolute moves, PC-relative fixups/relocs, or GOT loads.

Risks and sharp edges:
- Many paths silently return `Op`/`SDValue()` to defer or reject lowering; correctness depends on later legalizers/patterns handling those cases.
- Numerous operand indices are hard-coded for intrinsics; changes to intrinsic signatures can easily break lowering.
- Subtarget feature predicates are dense and generation-sensitive, especially for image encodings, D16 packing, GFX90A TFE restrictions, GFX1250 offset semantics, and trap behavior.
- Null handling in `lowerADDRSPACECAST` depends on `isKnownNonNull`, which is intentionally conservative and only recognizes a few node kinds.
- Memory operand sizing/alignment is adjusted manually in several places; incorrect widening can affect aliasing, cache policy, or legality.
- `copyToM0` and barrier lowering rely on glue and `M0` side effects, so scheduling/CSE assumptions are important.
- Several comments call out known workarounds, TODOs, or hardware bugs; these are likely regression-prone areas.

Study notes:
- Read this chunk as target-specific legalization policy rather than generic optimization code.
- Track each lowering by input layer: MachineInstr custom inserter, SelectionDAG operation lowering, result replacement, or intrinsic lowering.
- For image/buffer work, first identify intrinsic kind, data width, address width, cache policy, return shape, and generation encoding.
- For address-space casts, distinguish flat/local/private/global/constant32 paths and whether null must be preserved.
- For vector handling, note the backend preference for register-sized chunks and bitcast/pack strategies over stack legalization.
- For ABI-sensitive intrinsics, check OS, code object version, entry-function status, and availability of preloaded SGPRs before assuming a value source.
