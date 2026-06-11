## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.6.0 register bitfield header. It defines `#define` constants for register field shifts and masks, mostly for OTG timing generator blocks `OTG0`, `OTG1`, `OTG2`, and the beginning of `OTG3`. These macros are intended for low-level DRM AMDGPU display code that programs memory-mapped hardware registers through register read/modify/write helpers.

Important symbols are consistently named as:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

The visible register groups cover output timing generator configuration and status, including horizontal/vertical timing, blanking, sync polarity, trigger controls, interrupt controls, CRC capture windows/data, stereo/3D control, dynamic refresh rate controls, global synchronization, update locks, clock/reset control, and pipe update status.

Key visible functional areas:

- Timing setup: `OTG*_OTG_H_TOTAL`, `OTG*_OTG_H_BLANK_START_END`, `OTG*_OTG_V_TOTAL`, `OTG*_OTG_V_BLANK_START_END`, `OTG*_OTG_H_SYNC_A`, `OTG*_OTG_V_SYNC_A`.
- DRR / variable refresh support: `OTG*_OTG_V_TOTAL_MIN`, `MAX`, `MID`, `OTG*_OTG_V_TOTAL_CONTROL`, `OTG*_OTG_DRR_*`.
- Trigger and manual sync controls: `OTG*_OTG_TRIGA_CNTL`, `TRIGB_CNTL`, `*_MANUAL_TRIG`, `OTG*_OTG_MANUAL_FORCE_VSYNC_NEXT_LINE`.
- Status/readback: `OTG*_OTG_STATUS`, `STATUS_POSITION`, `STATUS_FRAME_COUNT`, pixel readback, CRC data, readback window controls.
- Interrupt controls: `OTG*_OTG_INTERRUPT_CONTROL`, vertical interrupt position/control registers, global sync status.
- Update coordination: `OTG*_OTG_UPDATE_LOCK`, `DOUBLE_BUFFER_CONTROL`, `MASTER_UPDATE_LOCK`, `GLOBAL_CONTROL0..4`, `VUPDATE_KEEPOUT`.
- CRC machinery: `OTG*_OTG_CRC_CNTL`, CRC window coordinates, CRC result fields, CRC signature masks.
- Clock/reset: `OTG*_OTG_CLOCK_CONTROL` fields such as `OTG_CLOCK_EN`, `OTG_SOFT_RESET`, `OTG_CLOCK_ON`, and `OTG_BUSY`.

There are no functions, types, includes, or executable logic in this chunk. Its only dependency is C preprocessor consumption by other AMD display driver code. Integration is ABI/hardware-facing: the numeric masks and shifts must exactly match the DCN 3.6.0 register specification, because downstream code will compose register values using these constants.

Risks are mostly correctness and maintainability risks typical of generated hardware headers. A wrong mask or shift can silently program the wrong hardware bits. Repeated blocks for `OTG0`, `OTG1`, and `OTG2` are structurally identical, so copy/generation errors may be hard to spot. Some names preserve hardware spelling, including `OTG_DRR_CONTOL2`, which looks misspelled but may be intentional and should not be “fixed” casually because consumers may reference the exact macro name.

Study notes: read this file as a register field dictionary, not as driver behavior. Pair these `_MASK` and `_SHIFT` macros with the corresponding address header and the driver helpers that use them. The repeated `OTG<n>` pattern indicates per-pipe/per-timing-generator register instances; behavior is determined by call sites that choose which OTG instance to program.
