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
