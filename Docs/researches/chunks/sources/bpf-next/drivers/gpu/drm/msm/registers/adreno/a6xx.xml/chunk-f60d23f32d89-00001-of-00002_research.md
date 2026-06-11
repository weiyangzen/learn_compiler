## `sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a6xx.xml`

**Purpose:** XML register database for Freedreno/MSM Adreno A6xx-family GPUs, also covering visible A7xx and A8xx variants. It defines MMIO register offsets, bitfields, enums, arrays, address alignment, register usage categories, and variant-specific layout differences for generated register headers/tools.

**Dependencies:** Imports common Adreno/Freedreno schema data: `freedreno_copyright.xml`, `adreno_common.xml`, `adreno_pm4.xml`, A6xx/A7xx/A8xx enums, perf counters, and descriptors. Many field types depend on imported symbols such as `a6xx_format`, `a6xx_tile_mode`, `a3xx_msaa_samples`, `adreno_compare_func`, `a5xx_address_mode`, `vgt_event_type`, and `a3xx_regid`.

**Important structure and symbols:**
- Root domain: `<domain name="A6XX" width="32" prefix="variant" varset="chip">`.
- Register usage convention is documented up front:
  - `cmd`: command-buffer/global setup style state.
  - `rp_blit`: renderpass/blit state, likely overwritten by render/blit command streams.
  - `init`: initialization-oriented state appears on some registers.
- Interrupt and fault state:
  - `A6XX_RBBM_INT_0_MASK`, `A6XX_CP_INT`, `A8XX_CP_GLOBAL_INT_MASK`, `A8XX_CP_INTERRUPT_STATUS_MASK_PIPE`, `A8XX_CP_HW_FAULT_STATUS_MASK_PIPE`.
  - CP fault/protection bitsets: `a6xx_cp_protect_status`, `a6xx_cp_protect_cntl`, `a8xx_cp_protect_cntl`.
- CP/ringbuffer/debug/control blocks:
  - `CP_RB_*`, `CP_SQE_*`, `CP_AQE_*`, `CP_CONTEXT_SWITCH_*`, `CP_PROTECT*`, `CP_ROQ_*`, `CP_ALWAYS_ON_*`, `CP_APERTURE_CNTL_*`.
  - A8xx introduces pipe/global naming and LPAC/BV/AQE split registers.
- RBBM/perf/debug:
  - `RBBM_STATUS*`, `RBBM_INT_*`, clock-control registers, perf counter arrays, pipe stat counters, secure video/TSB registers, DBGC debug bus and A8xx scoped perf registers.
- Memory/cache/interconnect:
  - UCHE, VBIF, GBIF register blocks, including variant movement of offsets and A8xx CCHE additions.
- Graphics pipeline state:
  - VSC binning/visibility stream registers.
  - GRAS clip, scissor, viewport, LRZ, VRS/foveation, A2D blit, raster state.
  - RB render target/depth/stencil/blend/resolve/CCU/GMEM/flag-buffer state.
  - VPC/PC geometry, clip/cull, streamout, stereo/multiview, tessellation, visibility stream, draw/event initiators.
  - VFD vertex fetch state.
  - SP shader program state for VS/HS/DS/GS/PS/CS, private memory, bindless bases, UAVs, constants, workgroup/NDRANGE, interpolation/sysval registers.
  - TPL1 texture/filter/border/A2D source state.

**Integration role:** This file is ABI/binary-tooling relevant because register names, offsets, bitfield packing, shifts, address alignment, and variant guards are likely consumed by code generators for DRM/MSM kernel headers, Mesa/Freedreno tooling, command stream decoders, crash dumps, and register tracing. The `usage` annotations also encode how generated tooling should classify state emission.

**Risks and sharp edges:**
- Same register names often have different offsets or layouts by variant, especially A6xx/A7xx vs A8xx.
- Some offsets are intentionally reused with variant guards; incorrect variant resolution would generate conflicting or wrong definitions.
- Several fields are explicitly guessed, unknown, or based on observed blob/kernel behavior (`UNKNOWN_*`, `UNK*`, TODO comments).
- Address fields use meaningful `align`, `shr`, and `type="address"`/`waddress"` metadata; dropping these would corrupt packet/register encoding.
- A8xx adds broader pipe/global/LPAC/BV split state, making assumptions from A6xx/A7xx unsafe.
- Some comments mention write-only/special registers and auto-increment ports, e.g. `VPC_SO_MAPPING_PORT`; tooling must not treat all registers as ordinary readable state.

**Study notes:**
- Track variant guards first; most complexity is not the field name but which GPU generation owns that layout.
- The `cmd` vs `rp_blit` distinction is central for understanding command-buffer state lifetime.
- Repeated paired blocks across GRAS/RB/SP/VPC often mirror each other but are not always identical.
- Comments are unusually valuable here: they document reverse-engineered behavior for LRZ, CCU cache sizing, private memory layout, shader preambles, streamout mapping, and compute dispatch tiling.
- This chunk ends inside `SP_CS_WGE_CNTL`; subsequent fields and closing structure are not visible here.
