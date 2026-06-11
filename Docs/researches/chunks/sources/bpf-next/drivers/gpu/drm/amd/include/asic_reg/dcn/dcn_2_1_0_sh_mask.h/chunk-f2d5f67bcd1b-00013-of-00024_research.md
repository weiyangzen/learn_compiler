## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`

Partial view of the DCN 2.1.0 ASIC register-mask header for AMD display timing generators. This chunk is almost entirely preprocessor constants for `OTG3_`, `OTG4_`, and `OTG5_` address blocks, with each register field exposed as paired `__SHIFT` and `__MASK` macros. The purpose is mechanical but critical: provide exact bitfield metadata for programming output timing generator hardware without hardcoding literals in driver logic.

Important symbol groups visible here:
- Core timing/state: `OTG*_OTG_H/V_*`, `OTG*_OTG_CONTROL`, `OTG*_OTG_STATUS`, `OTG*_OTG_STATUS_POSITION`, `OTG*_OTG_DOUBLE_BUFFER_CONTROL`, `OTG*_OTG_UPDATE_LOCK`.
- Variable refresh / range timing: `OTG*_OTG_V_TOTAL_{MIN,MAX,MID,CONTROL}`, `OTG*_OTG_DRR_CONTROL`, `OTG*_OTG_RANGE_TIMING_INT_STATUS`.
- Triggering / sync / interrupts: `OTG*_OTG_TRIGA_*`, `OTG*_OTG_TRIGB_*`, `OTG*_OTG_INTERRUPT_CONTROL`, `OTG*_OTG_VERTICAL_INTERRUPT{0,1,2}_*`, `OTG*_OTG_GLOBAL_SYNC_STATUS`.
- Stereo / 3D / snapshot / GSL: `OTG*_OTG_STEREO_*`, `OTG*_OTG_3D_STRUCTURE_CONTROL`, `OTG*_OTG_SNAPSHOT_*`, `OTG*_OTG_GSL_*`.
- Validation / diagnostics / output formatting: `OTG*_OTG_CRC_*`, `OTG*_OTG_PIXEL_DATA_READBACK*`, `OTG*_OTG_BLANK_DATA_COLOR*`, `OTG*_OTG_BLACK_COLOR*`, `OTG*_OTG_STATIC_SCREEN_CONTROL`, `OTG*_OTG_PIPE_UPDATE_STATUS`, `OTG*_OTG_DSC_START_POSITION`.

Dependencies and integration role visible from the chunk:
- This header depends on matching register-address definitions elsewhere; masks/shifts alone are not enough to access MMIO.
- The repeated `OTG3`/`OTG4`/`OTG5` blocks show one programming model replicated across multiple hardware timing-generator instances.
- Driver code that assembles register values can use these macros to set timing, VRR/DRR behavior, CRC capture windows, stereo/3D state, DSC start positions, and interrupt routing in a per-pipe way.

Risks:
- The file is highly repetitive and largely copy/generated; the main failure mode is silent misprogramming if a mask/shift is wrong for one instance.
- Several fields are wide and timing-sensitive (`V_TOTAL`, keepout/update-lock windows, interrupt clear/ack bits), so off-by-one or wrong-instance use would be hard to detect at compile time.
- The chunk begins/ends mid-file, so any review of correctness should compare these instance blocks against neighboring OTG blocks and the address header, not this chunk alone.

Study notes:
- Treat this as schema, not behavior: the meaning comes from naming conventions and grouping, not control flow.
- The fastest way to read it is by register family, then by instance; `OTG3`, `OTG4`, and `OTG5` are near-identical templates.
- The most integration-relevant families in this chunk are update-lock/double-buffering, DRR/range timing, CRC capture, and interrupt/status registers, because those define how display state changes are safely staged and observed.
