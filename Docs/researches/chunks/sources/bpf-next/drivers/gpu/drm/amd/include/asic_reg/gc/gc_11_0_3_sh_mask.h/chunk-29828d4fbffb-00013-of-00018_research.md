## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`

This chunk is a hardware register bitfield mask/shift header for AMD GC 11.0.3 GPU blocks. It contains only C preprocessor constants: no functions, types, includes, or executable logic are visible. The macros define how driver code should pack, extract, or test individual fields in 32-bit MMIO/register values.

Important symbol families visible:

- `*_SHIFT` and `*_MASK` pairs are the central API. Examples: `GRBM_GFX_INDEX__SE_INDEX__SHIFT` plus `GRBM_GFX_INDEX__SE_INDEX_MASK`.
- CP/command processor coherence and control: `CP_ME_COHER_*`, `CP_GFX_CNTL`, `CP_CPC_IC_OP_CNTL`.
- Geometry/frontend draw state: `VGT_PRIMITIVE_TYPE`, `VGT_INDEX_TYPE`, `GE_CNTL`, `GE_*`, `VGT_NUM_INDICES`, `VGT_NUM_INSTANCES`.
- Raster/screen trap/debug registers: `PA_SC_*TRAP_SCREEN*`, `PA_SC_SCREEN_EXTENT_*`.
- Shader/cache controls: `SQ_THREAD_TRACE_USERDATA_*`, `SQC_CACHES`, `SPI_CONFIG_CNTL*`, `SPI_WAVE_LIMIT_CNTL`, `SPI_ATTRIBUTE_RING_*`.
- GDS/global data share and streamout counters: `GDS_RD_*`, `GDS_WR_*`, `GDS_ATOM_*`, `GDS_GWS_*`, `GDS_STRMOUT_*`.
- RS64/MES/MEC command processor blocks under `addressBlock: gc_cprs64dec`: `CP_MES_*`, `CP_MEC_*`, and `CP_GFX_RS64_*`.
- Cache/memory fabric blocks: `GL1*`, `CH*`, and `GL2C*` under `gc_gl1dec`, `gc_chdec`, and `gc_gl2dec`.

Dependencies are implicit rather than included here. This header is meant to be consumed by low-level AMDGPU DRM code that already knows register addresses, MMIO access helpers, and register programming sequences. It likely pairs with corresponding register offset headers, but that pairing is not visible in the chunk.

Integration role: these macros are ABI/binary-tooling-relevant because they encode hardware register layouts. Driver code can use them to construct register writes, decode status registers, configure GPU queues/cache behavior, enable/disable interrupts, select shader engine/index broadcasting, program doorbells, and manipulate MES/MEC/RS64 control state. The `addressBlock` comments divide the file by hardware decode block and help readers map related registers to GC subunits.

Risks and sharp edges:

- A single incorrect shift or mask changes hardware behavior; there is no type safety or runtime validation.
- Many fields are split across low/high registers, especially addresses, counters, timers, and instruction pointers. Callers must preserve ordering and width assumptions.
- Repeated aperture and doorbell definitions invite copy/paste mistakes in consumers.
- Reserved/unused fields are exposed as masks in several places; writing them casually may violate hardware programming rules.
- Masks use `L` suffix constants. Consumers should be careful with signedness and width when combining with 64-bit values.

Study notes: read names as `REGISTER__FIELD_{SHIFT,MASK}`. The mask gives the positioned bit range; the shift gives the amount needed after masking or before OR-ing. Blocks such as `CP_MES_DC_APERTURE0..15`, `CP_MEC_DC_APERTURE0..15`, and `CP_GFX_RS64_DC_APERTURE*` show repeated per-aperture register layouts. Cache control/status groups (`GL1C_CTRL`, `GL1C_STATUS`, `GL2C_CTRL*`, `CHC_STATUS`) are especially useful for understanding low-level GPU memory-path diagnostics.
