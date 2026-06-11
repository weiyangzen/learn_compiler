## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`

This chunk is a generated bitfield-mask header for DCN 2.1 display controller OTG registers. It defines `__SHIFT` and `_MASK` macros for many `OTG*` registers, covering full register families for `OTG0`, `OTG1`, `OTG2`, and the start of `OTG3`. The file is data-only: no functions, only preprocessor constants that let driver code pack/unpack MMIO register fields.

Important visible symbol groups:
- Timing and sync: `OTG*_OTG_H_TOTAL`, `H_BLANK_START_END`, `H_SYNC_A`, `V_TOTAL`, `V_BLANK_START_END`, `V_SYNC_A`, `STATUS_POSITION`.
- Dynamic timing / DRR / update windows: `V_TOTAL_MIN/MAX/MID`, `V_TOTAL_CONTROL`, `VSTARTUP_PARAM`, `VUPDATE_PARAM`, `VREADY_PARAM`, `VUPDATE_KEEPOUT`, `DOUBLE_BUFFER_CONTROL`, `MASTER_UPDATE_LOCK`, `GLOBAL_CONTROL0/1/2/3`, `DRR_CONTROL`.
- Triggering / interrupts / snapshots: `TRIGA_CNTL`, `TRIGB_CNTL`, manual trigger registers, `FORCE_COUNT_NOW_CNTL`, `VERTICAL_INTERRUPT{0,1,2}_*`, `INTERRUPT_CONTROL`, `SNAPSHOT_*`, `GLOBAL_SYNC_STATUS`, `RANGE_TIMING_INT_STATUS`.
- Output behavior: `CONTROL`, `BLANK_CONTROL`, `FLOW_CONTROL`, `CLOCK_CONTROL`, `PIPE_ABORT_CONTROL`, `REQUEST_CONTROL`.
- Stereo / 3D / sync-link features: `STEREO_*`, `3D_STRUCTURE_CONTROL`, `GSL_CONTROL`, `GSL_WINDOW_*`, `GSL_VSYNC_GAP`.
- Diagnostics / validation: `PIXEL_DATA_READBACK*`, `CRC_CNTL`, `CRC_CNTL2`, CRC window/data registers, `STATIC_SCREEN_CONTROL`, `PIPE_UPDATE_STATUS`, `SPARE_REGISTER`.

Dependencies visible in the chunk are minimal: C preprocessor use and consistent naming conventions across address blocks such as `dce_dc_optc_otg1_dispdec`. The integration role is to provide ABI-stable hardware field definitions that other source uses when constructing register values; the repeated per-instance blocks show the same OTG programming model is replicated across multiple display pipes.

Risks and caveats:
- The chunk begins mid-definition (`__SHIFT 0x10`), so this is not a complete view of the file.
- Because the file is highly repetitive, any generation error or manual edit would likely propagate across all OTG instances.
- Many fields are status or clear bits (`*_OCCURRED`, `*_CLEAR`, `*_INT_STATUS`, `*_PENDING`); misuse can easily produce wrong acknowledge/write behavior.
- Width-sensitive fields matter: many coordinates use 15-bit masks, color channels use 10-bit plus extension bits, counters vary between 24-bit and 31-bit.
- Instance prefixes are the main namespace separator; cross-instance copy/paste mistakes are an obvious hazard.

Study notes:
- Read each register as a `(SHIFT, MASK)` pair set; the macros are intended for bitfield composition/extraction, not standalone semantics.
- The OTG blocks are structurally parallel across `OTG0`/`OTG1`/`OTG2`, so understanding one register family usually transfers directly to the others.
- The most important conceptual clusters in this chunk are timing generation, deferred update locking/double-buffering, interrupts/events, stereo/3D control, and CRC/readback diagnostics.
