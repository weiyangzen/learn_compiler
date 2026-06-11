# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_offset.h`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_offset.h/chunk-00bf10bb4649-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_offset.h/chunk-00bf10bb4649-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_offset.h/chunk-00bf10bb4649-00003-of-00004_research.md` |
| 4 | 786432-789533 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_offset.h/chunk-00bf10bb4649-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-00bf10bb4649-00001-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_offset.h`

This chunk is an AMDGPU hardware register offset header for the `gc_9_2_1` graphics core ASIC family. It contains preprocessor constants mapping named GC/MMIO registers to numeric register offsets, plus matching `_BASE_IDX` constants. The file is guarded by `_gc_9_2_1_OFFSET_HEADER` and carries an AMD MIT-style license.

Important symbols are all `#define` register names, grouped by generated comments such as `addressBlock` and `base address`. Visible blocks include `gc_grbmdec`, `gc_cpdec`, `gc_padec`, `gc_sqdec`, `gc_shsdec`, `gc_tpdec`, `gc_gdsdec`, `gc_rbdec`, multiple VM/UTCL2 blocks, `gc_ea_gceadec`, `gc_tcdec`, `gc_shdec`, and the beginning of `gc_cppdec`. Examples include GRBM control/status registers, CP ring and queue status registers, VGT/PA pipeline registers, SQ shader/debug/thread-trace registers, VM context and invalidation registers, memory aperture registers, render backend/tile mode registers, shader program/user-data registers, and compute dispatch registers.

The values appear to be register offsets in dword register space, not byte addresses. The comments list hardware block base addresses such as `0x8000`, `0x8200`, and `0xb000`, while the macros define compact offsets such as `mmGRBM_CNTL 0x0000`, `mmCP_STAT 0x01a0`, and `mmCOMPUTE_PGM_LO 0x0e0c`. Consumers elsewhere in the AMDGPU driver likely combine these offsets with register access helpers and ASIC-specific base-index tables. The `_BASE_IDX` entries are uniformly `0` in this visible chunk, indicating a single base index for these visible registers.

Several aliases intentionally share the same offset. For example, `mmCP_RB0_RPTR` and `mmCP_RB_RPTR` both map to `0x01c0`; many SQ instruction encoding/debug symbols map to `0x037f`; multiple thread-trace word formats map to `0x03b0` or `0x03b1`. These are important ABI/tooling details: code must treat duplicate offsets as hardware aliases or indirect-format selectors, not as accidental duplicate definitions.

Dependencies are purely C preprocessor based. This header defines constants only; it declares no functions, structs, enums, or includes. Its integration role is as a low-level register map consumed by AMDGPU GC 9.2.1 code, register programming paths, diagnostics, reset/debug flows, VM setup, shader dispatch setup, and possibly generated register field headers paired with this offset header.

Risks center on correctness and synchronization with hardware documentation/generated sources. A wrong offset can cause writes to the wrong MMIO register, affecting GPU initialization, VM invalidation, shader execution, reset behavior, or fault handling. Because this is a partial chunk, the ending is incomplete at `mmCP_DFY_STAT_BASE_IDX`; do not assume the file’s full register coverage or closing guard from this excerpt alone. Duplicate offsets should not be “deduplicated” mechanically during refactors.

Study notes: read this as generated hardware ABI data rather than hand-authored logic. The address-block comments are the best map for navigating subsystems. For driver tracing, start from visible families: `GRBM_*` for global graphics status/control, `CP_*` for command processor state, `VM_*`/`MC_VM_*` for virtual memory and apertures, `SPI_SHADER_*` and `COMPUTE_*` for shader program dispatch state, and `SQ_*` for shader queue/debug/thread-trace state.

### Chunk 2: `chunk-00bf10bb4649-00002-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_offset.h`

This chunk is a generated-style AMD GPU register offset header for the `gc_9_2_1` graphics core. It contains only preprocessor constants: `#define` register names mapped to hexadecimal offsets, plus companion `*_BASE_IDX` constants selecting an address base index. There are no functions, structs, control flow, or includes visible in this slice.

Important symbol groups visible here:

- Command processor / queue control: `mmCP_*`, `mmCPC_*`, `mmCPF_*`, `mmCPG_*`
  - Ring buffer setup and state: `mmCP_RB0_BASE`, `mmCP_RB_CNTL`, `mmCP_RB_WPTR`, `mmCP_RB_DOORBELL_CONTROL`, `mmCP_RB*_ACTIVE`
  - Interrupt and error state: `mmCP_INT_CNTL`, `mmCP_INT_STATUS`, `mmCP_FATAL_ERROR`, `mmCP_GFX_ERROR`
  - MEC/ME pipe controls: `mmCP_ME{0,1,2}_PIPE*_PRIORITY`, `mmCP_ME*_PIPE*_INT_CNTL`, `mmCP_ME*_PIPE*_INT_STATUS`
  - HQD/MQD queue descriptors: `mmCP_HQD_*`, `mmCP_MQD_*`
- SPI/shader processor interface: `mmSPI_*`
  - Debug/trap controls: `mmSPI_GDBG_*`
  - Compute queue reset: `mmSPI_COMPUTE_QUEUE_RESET`
  - CU reservation controls: `mmSPI_RESOURCE_RESERVE_CU_*`, `mmSPI_RESOURCE_RESERVE_EN_CU_*`
  - Pixel shader input controls: `mmSPI_PS_INPUT_CNTL_*`
- Graphics pipeline state registers under `gc_gfxdec0`:
  - Depth buffer: `mmDB_*`
  - Color buffer: `mmCB_*`
  - Primitive assembly / scan converter: `mmPA_*`
  - Vertex geometry/tessellation: `mmVGT_*`
  - Shader export/blending: `mmSX_*`
- GDS/global data share: `mmGDS_*`, including per-VMID base/size mappings, GWS/OA ownership, reset, context-switch counters.
- Reliability and diagnostics: `mmRAS_*`, `mmDIDT_*`, `mmGC_CAC_*`, `mmGC_DIDT_*`, `mmGC_EDC_*`.
- User/context registers: `mmSCRATCH_REG*`, stream-out counters, pipeline statistics, DMA/coherency controls.

The `addressBlock` comments are the main visible organization mechanism. They associate ranges with hardware blocks and base addresses, for example `gc_cppdec2`, `gc_spipdec`, `gc_cpphqddec`, `gc_gdspdec`, `gc_rasdec`, `gc_gfxdec0`, and `gc_gfxudec`. The offsets themselves are relative register identifiers used by AMDGPU register access helpers elsewhere, while `*_BASE_IDX` distinguishes which register base table entry to use. In this chunk, most early CP-style registers use base index `0`; `gc_gfxdec0` and `gc_gfxudec` registers use base index `1`.

There are several intentional aliases where different symbolic names share the same offset, likely for compatibility with naming used by different engines or driver generations. Examples include `mmCP_RB0_BASE` / `mmCP_RB_BASE`, `mmCP_ME0_PIPE_PRIORITY_CNTS` / `mmCP_RING_PRIORITY_CNTS`, `mmCP_HQD_DMA_OFFLOAD` / `mmCP_HQD_OFFLOAD`, `mmCP_PIPEID` / `mmCP_RINGID`, and `mmCP_ATOMIC_PREOP_*` / `mmCP_ME_ATOMIC_PREOP_*`.

Dependencies are implicit: this header is useful only to C/C++ source that includes it and passes these constants into AMDGPU register read/write macros. No bitfield definitions are visible here, so field-level interpretation must come from paired mask/shift headers or hardware documentation not present in this chunk.

Integration role: this file is part of the AMD DRM ASIC register database. It gives compile-time register identifiers for low-level graphics initialization, queue setup, interrupt handling, command submission, debugging, power/error management, and performance/statistics collection.

Risks and study notes:

- Treat values as hardware ABI. Incorrect offsets or base indices can cause writes to the wrong GPU register.
- Do not deduplicate aliases mechanically; shared offsets may preserve semantic names expected by different driver code paths.
- The chunk begins and ends mid-file, so header guards, license, includes, and later register ranges are not visible.
- Because this is offset-only data, behavioral meaning requires cross-referencing call sites and paired field definition headers.
- The visible trailing line ends at `#define`, indicating the chunk is truncated in the middle of the next constant.

### Chunk 3: `chunk-00bf10bb4649-00003-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_offset.h`

This chunk is a register-offset catalog for the AMD GC 9.2.1 graphics IP. It is pure preprocessor data: `#define` names map hardware registers or indexed-register addresses to numeric offsets, with `*_BASE_IDX` companions and visible `addressBlock` / `base address` comments partitioning the MMIO space. In this partial view, the file covers command processor, graphics pipeline, tracing/debug, GDS, performance-monitoring, RLC/power-management, virtualization, and indirect-indexed register blocks.

Important symbol groups visible here:
- `mmCP_*`: command processor / microcode / indirect-buffer programming. Examples include CE/IB base+size registers (`mmCP_CE_IB1_BASE_LO`, `mmCP_IB2_BUFSZ`), completion/status (`mmCP_PFP_COMPLETION_STATUS`, `mmCP_CE_COMPLETION_STATUS`), metadata bases, coherency control, and hypervisor/microcode load registers (`mmCP_HYP_*`, `mmCP_PFP_UCODE_*`, `mmCP_ME_RAM_*`, `mmCP_MEC_ME*_UCODE_*`).
- Graphics pipeline state: `mmVGT_*`, `mmWD_*`, `mmIA_*`, `mmPA_*`, `mmDB_*`, `mmSPI_*`, `mmSQ_THREAD_TRACE_*`, `mmSQC_*`, `mmTA_*`. These offsets back primitive setup, draw/index state, streamout, thread trace, occlusion/z counters, and shader interface control.
- Perf counter result blocks (`gc_perfddec`, `gc_utcl2_*pfc*ntrdec`): `*_PERFCOUNTER*_LO/HI` pairs for many sub-blocks (`GRBM`, `WD`, `IA`, `VGT`, `PA_SC`, `SPI`, `SQ`, `SX`, `GDS`, `TA`, `TD`, `TCP`, `TCC`, `CB`, `DB`, `RLC`, `RMI`, `ATC_L2`, `MC_VM_L2`).
- Perf counter select/control blocks (`gc_perfsdec`, `gc_utcl2_*cntldec`): `*_SELECT`, `*_SELECT1`, global perfmon control, SPM ring/config registers, and result-control registers. This is the programming side paired with the result registers above.
- `mmRLC_*`: runlist/controller and power-gating domain control, timers, SMU handshake, clock counters, SPM, SRM, UTCL1/UTCL2, virtualization scheduling, semaphores, and scratch registers.
- `mmCGTS_*`, `mmCGTT_*`, `mmSQ_POWER_THROTTLE*`, `mm*_CGTT_*`: clock-gating / throttling / per-CU power-control registers in `gc_pwrdec` and `gc_ea_pwrdec`.
- Virtualization / shared-VM / ATS / IOMMU: `mmMC_VM_FB_SIZE_OFFSET_VF*`, `mmVM_IOMMU_*`, `mmVM_PCIE_ATS_CNTL*`, `mmMC_SHARED_ACTIVE_FCN_ID`, plus `mmRLC_GPU_IOV_*` scheduling and VF control.
- Indexed-register spaces: `ixGC_CAC_*`, `ixSE_CAC_*`, `ixSQ_*`, `ixDIDT_*`. These are not normal `mm` offsets; they are indirect-index addresses for CAC, shader debug/wave inspection, and DIDT throttling/stall tuning.

Dependencies and integration role:
- This header depends on surrounding driver code to perform actual MMIO or indexed-register access; no accessors or bitfields are defined here.
- It is part of the low-level hardware ABI for this ASIC generation: driver logic, firmware loaders, perf tooling, tracing, virtualization, and power-management code all need these exact numeric offsets.
- The visible `addressBlock` segmentation implies consumers must combine block base addresses with these per-block offsets correctly.

Risks:
- The file is offset-only. Safe use requires matching field/mask definitions elsewhere; writing raw values from this file alone would be error-prone.
- There are deliberate aliases sharing offsets, especially in hypervisor/non-hypervisor microcode registers (`mmCP_HYP_*` and non-`HYP` names at the same address). Consumers must choose the semantically correct alias.
- Many registers come in low/high 64-bit halves, select/result pairs, or per-instance arrays (`VF0..VF15`, `CU0..CU15`, `PERFCOUNTER0..15`); off-by-one and pairing mistakes are easy.
- `*_BASE_IDX` is uniformly `1` in this chunk, suggesting a fixed register bank/index convention; misuse of the surrounding addressing model would silently target the wrong block.

Study notes:
- Read this header as a machine-generated register map, not handwritten logic.
- The chunk starts mid-file and ends mid-`didtind`; treat it as incomplete coverage of the ASIC.
- A useful way to study it is by block family: CP submission/microcode, draw pipeline state, perf result vs perf select/control, RLC/power, virtualization, then indexed debug/throttle spaces.

### Chunk 4: `chunk-00bf10bb4649-00004-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_offset.h`

This chunk is the tail of an AMD GPU register-offset header for the `gc_9_2_1` graphics core register map. It contains preprocessor constants mapping symbolic DIDT-related register names to numeric offsets, then closes the header guard with `#endif`.

Important visible symbols are `ixDIDT_TCP_*`, `ixDIDT_*_STALL_EVENT_COUNTER`, and `ixDIDT_*_EDC_THRESHOLD` macros. The offsets cover TCP throttle/control/status registers, TCP weight registers, EDC stall patterns and delays, stall event counters for SQ/DB/TD/TCP/DBR blocks, and per-block control/threshold registers.

Dependencies are purely preprocessor-level: consumers include this header and use these constants when programming or reading ASIC registers. No functions, types, or runtime logic are visible in this chunk.

Integration role: this file likely supports AMDGPU register access code by giving stable names to hardware offsets for GC 9.2.1. These constants are ABI/binary-tooling relevant in the sense that incorrect offsets would cause MMIO/register access to target the wrong hardware register.

Risks and study notes: the first visible line is only `0x006b`, so this chunk begins mid-definition and cannot be interpreted alone. The register values are dense and hardware-specific; edits should be treated as generated or specification-derived data unless the source register database is available. The closing `#endif` indicates this is the final part of the header.
