## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`

Purpose: this chunk is a hardware interface header for AMD GC 9.0 GPU registers. It contributes only preprocessor constants, using the standard `REG__FIELD__SHIFT` and `REG__FIELD_MASK` pattern so driver code can pack/unpack MMIO register fields without hardcoding bit positions.

Important symbols/configuration:
- Command processor and scheduler control: `CP_SD_CNTL`, `CP_SOFT_RESET_CNTL`, `CP_CPC_GFX_CNTL`, then a large `CP_HQD_*` / `CP_MQD_*` family for queue descriptors, doorbells, VMIDs, dequeue/offload, EOP, context save, and error state.
- Shader/pipe/debug control in `gc_spipdec`: `SPI_ARB_*`, `SPI_CDBG_*`, `SPI_GDBG_*`, `SPI_RESOURCE_RESERVE_*`, `SPI_COMPUTE_WF_CTX_SAVE`.
- Power/throttling blocks: `GC_CAC_*`, `GC_DIDT_*`, `GC_EDC_*`, plus indirect access pairs like `*_IND_INDEX` / `*_IND_DATA`.
- Cache/translation/watch blocks in `gc_tcpdec`: `TCP_WATCH[0-3]_*`, `TCP_GATCL1_*`, `TCP_UTCL1_*`, `TCP_PERFCOUNTER_FILTER*`.
- GDS partitioning/reset/context-switch state in `gc_gdspdec`: `GDS_VMID*`, `GDS_GWS_VMID*`, `GDS_OA_VMID*`, `GDS_GWS_RESET*`, `GDS_*CTXSW_*`.
- RAS signature capture in `gc_rasdec`: `RAS_*_SIGNATURE*`, `RAS_SIGNATURE_CONTROL`.
- Depth/stencil and scissor/raster state in `gc_gfxdec0`: `DB_*`, `PA_SC_*`, `PA_SU_*`, `CB_TARGET_MASK`, `TA_BC_BASE_ADDR`, `COHER_DEST_BASE_*`.

Dependencies:
- Intended to be consumed by low-level AMDGPU/DRM code that already knows register addresses; this file only supplies field masks/shifts, not register offsets or access helpers.
- Works with generic bitfield idioms such as `(value << SHIFT) & MASK` and `field = (reg & MASK) >> SHIFT`.

Integration role:
- ABI/binary-tooling relevant because these constants define the software view of GPU register layouts.
- Likely shared across queue management, VM/context switching, debug/trap handling, power management, cache invalidation, RAS diagnostics, and depth/stencil programming paths.

Risks:
- The file is highly repetitive and appears generated; manual edits would be brittle and easy to desynchronize from hardware docs.
- Many fields encode addresses with alignment implied by shifts, for example `*_BASE_ADDR__SHIFT 0x2`, `*_ADDR__SHIFT 0xc`, `TCP_WATCH*_ADDR_L__SHIFT 0x6`; misuse can silently corrupt programmed addresses.
- Several control registers mix enable/status bits in one word, so callers must preserve unrelated bits carefully.
- This chunk begins mid-definition (`_CNTL__SPI_EN__SHIFT`), so it is not a complete view of the surrounding register group.

Study notes:
- Treat each `addressBlock` comment as a functional subsystem boundary.
- The `CP_HQD_*` area is the densest integration surface here: it describes queue memory layout, polling/report addresses, doorbells, scheduling, EOP handling, and context save.
- The `DB_*` and `PA_SC_*` macros are classic graphics pipeline state programming definitions, while `TCP_*` and `GDS_*` are more memory/system-side control surfaces.
- For reverse reading, pair each `*_SHIFT` with its `*_MASK`; the naming is consistent enough to reconstruct field widths quickly.
