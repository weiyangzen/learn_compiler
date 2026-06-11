## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`

This chunk is a generated-style register bitfield header for DCN 3.1.2 display timing hardware, specifically OTG/OPTC display blocks. It contains only `#define` constants for bit `__SHIFT` and `__MASK` values, with visible coverage of the end of `OTG0`, full repeated blocks for `OTG1` and `OTG2`, and the start of `OTG3`. The `addressBlock:` comments (`dce_dc_optc_otg1_dispdec`, etc.) show these macros are grouped per hardware instance.

Important symbol families:
- Core timing/programming: `OTG*_OTG_H_TOTAL`, `H_BLANK_START_END`, `H_SYNC_A`, `V_TOTAL`, `V_TOTAL_MIN/MAX/MID`, `V_BLANK_START_END`, `V_SYNC_A`.
- Runtime control/state: `OTG*_OTG_CONTROL`, `MASTER_EN`, `STATUS`, `STATUS_POSITION`, `COUNT_CONTROL`, `CLOCK_CONTROL`, `UPDATE_LOCK`, `DOUBLE_BUFFER_CONTROL`, `PIPE_UPDATE_STATUS`.
- Sync/interrupt/event handling: `VERTICAL_INTERRUPT[0-2]_*`, `GLOBAL_SYNC_STATUS`, `INTERRUPT_CONTROL`, `FORCE_COUNT_NOW_CNTL`, `VERT_SYNC_CONTROL`, `VSYNC_NOM_INT_STATUS`.
- Variable refresh / DRR: `V_TOTAL_CONTROL`, `DRR_TIMING_INT_STATUS`, `DRR_V_TOTAL_REACH_RANGE`, `DRR_V_TOTAL_CHANGE`, `DRR_TRIGGER_WINDOW`, `DRR_CONTROL`.
- Stereo / 3D / GSL / CRC instrumentation: `STEREO_*`, `3D_STRUCTURE_CONTROL`, `GSL_*`, `CRC_CNTL`, `CRC_CNTL2`, `CRC[0-3]_DATA_*`, CRC window controls.
- Compression/request plumbing: `DSC_START_POSITION`, `M_CONST_DTO0/1`, `REQUEST_CONTROL`.

Dependencies and integration role:
- These macros are not executable code; they are lookup data for low-level DRM/AMD display code that reads/writes MMIO registers.
- They depend on companion register-address headers and helper macros/functions elsewhere that combine register addresses with these shift/mask definitions.
- The repeated `OTG0`/`OTG1`/`OTG2`/`OTG3` naming indicates one programming model replicated across multiple display pipes, which lets driver code target a specific timing generator instance with the matching macro set.

Risks:
- High copy/paste or generator drift risk: the same register families repeat across instances, so a bad emitted mask/shift would be hard to spot manually.
- No type safety: `_SHIFT` and `_MASK` pairs are easy to mix up, and field width assumptions are encoded only numerically.
- Partial-chunk caveat: the chunk begins mid-token and ends in the middle of `OTG3_OTG_DRR_V_TOTAL_CH...`, so this is not a complete view of either the file or the `OTG3` block.

Study notes:
- Read these as ABI-level hardware field definitions, not business logic.
- For understanding driver behavior, trace one family across instances, e.g. `V_TOTAL_CONTROL`, `DOUBLE_BUFFER_CONTROL`, or `GLOBAL_SYNC_STATUS`; the repetition reveals which timing features are standardized per OTG.
- The most behaviorally important areas in this chunk are likely DRR/VRR programming, update-lock/double-buffer sequencing, interrupt signaling, and CRC/snapshot/debug capture paths.
