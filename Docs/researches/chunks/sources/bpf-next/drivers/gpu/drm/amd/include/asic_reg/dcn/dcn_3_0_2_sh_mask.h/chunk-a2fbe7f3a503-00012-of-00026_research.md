## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`

Partial auto-generated register bitfield header for DCN 3.0.2 OTG blocks. This chunk is almost entirely `#define` pairs of `__SHIFT` and `__MASK` constants for display timing generator instances `OTG1`, `OTG2`, `OTG3`, and the start of `OTG4`, grouped by `addressBlock` comments such as `dce_dc_optc_otg2_dispdec`. Its purpose is to give low-level driver code stable symbolic access to packed MMIO register fields without hardcoding literal bit positions.

Important visible symbol families:
- Timing and sync programming: `OTG*_OTG_H_TOTAL`, `H_BLANK_START_END`, `H/V_SYNC_A`, `V_TOTAL_{MIN,MAX,MID,CONTROL}`, `VSTARTUP_PARAM`, `VUPDATE_PARAM`, `VREADY_PARAM`.
- Interrupts and trigger plumbing: `OTG*_OTG_INTERRUPT_CONTROL`, `VERTICAL_INTERRUPT{0,1,2}_*`, `TRIGA_*`, `TRIGB_*`, `FORCE_COUNT_NOW_CNTL`, `VSYNC_NOM_INT_STATUS`, `SNAPSHOT_*`.
- Update/locking flow: `UPDATE_LOCK`, `DOUBLE_BUFFER_CONTROL`, `MASTER_UPDATE_LOCK`, `GLOBAL_CONTROL{0..4}`, `VUPDATE_KEEPOUT`, `PIPE_UPDATE_STATUS`, `MANUAL_FLOW_CONTROL`.
- Stereo / interlace / 3D: `STEREO_STATUS`, `STEREO_CONTROL`, `STEREO_FORCE_NEXT_EYE`, `INTERLACE_CONTROL`, `INTERLACE_STATUS`, `3D_STRUCTURE_CONTROL`.
- Validation / diagnostics / special modes: `CRC_CNTL`, `CRC_CNTL2`, CRC window/data registers, `STATIC_SCREEN_CONTROL`, `GSL_*`, `DRR_*`, `PIXEL_DATA_READBACK*`, `CLOCK_CONTROL`, `SPARE_REGISTER`.

Dependencies and integration role:
- This header depends on surrounding register-access code to combine these masks/shifts with read/modify/write helpers; by itself it contains no executable logic.
- Naming shows tight coupling to AMD display controller code that programs per-pipe OTG hardware. The repeated `OTG2`/`OTG3`/`OTG4` blocks indicate the same register layout replicated across hardware instances, which is typical for per-display-pipeline programming.

Risks visible from the chunk:
- Very high duplication across OTG instances; manual edits would be error-prone, so this is likely generated and should be treated as generated data.
- Correct use requires pairing each `MASK` with its matching `SHIFT`; mixing instances or fields would silently program wrong bits.
- Many control bits affect synchronization and update timing (`DOUBLE_BUFFER_CONTROL`, `MASTER_UPDATE_LOCK`, `GLOBAL_SYNC_STATUS`, `DRR_*`), so misuse could create hard-to-debug display races rather than obvious build failures.
- The chunk is truncated mid-register block (`OTG4_OTG_VERT_SYNC_CON...`), so it is not a complete view of the file.

Study notes:
- Read this as a hardware map, not business logic. The useful structure is the repeated register families, not individual literals.
- The most important conceptual clusters in this chunk are: frame timing, deferred register update windows, stereo/3D state, CRC capture windows, DRR/vtotal modulation, and GSL/global sync coordination.
- `__SHIFT`/`__MASK` pairs are the ABI-relevant surface here: driver code elsewhere will encode/decode raw register values using these exact constants.
