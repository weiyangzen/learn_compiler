## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`

This chunk is a generated register bitfield header for AMD DCN 3.0.2 display hardware. It defines `__SHIFT` and `__MASK` macros, not executable logic. The visible portion covers several hardware address blocks and exposes the software-facing layout of MMIO registers used by DRM/DC display code.

- Purpose: provide compile-time field encodings for low-level register programming. The chunk is effectively an ABI map between driver code and display engine blocks such as DP stream encoders, HDMI/TMDS DIG blocks, VPG packet generators, AFMT audio formatting, and DME metadata handling.
- Important symbols:
  - `DP0_DP_SEC_*` and `DP1_DP_SEC_*`: secondary data packet control for DisplayPort, including stream/audio/metadata packet enables, GSP0-11 scheduling, send status, line references, line numbers, collision/audio mute status, metadata packet transmission, MSE/MSO scheduling, DSC control, ALPM, and double-buffer control.
  - `VPG1_*` / `VPG2_*`: generic packet byte access plus frame-update and immediate-update control/status for VPG packet injection.
  - `AFMT1_*`: HDMI/DP audio packet formatting, IEC60958 channel-status fields, audio infoframes, CRC/test/ramp controls, source selection, and AFMT memory power state.
  - `DME1_*`: metadata engine enable/requestor/stream type plus metadata double-buffer and memory-power control.
  - `DIG1_*`: DIG frontend/backend selection, CRC/test pattern generation, FIFO status, HDMI metadata/audio/ACR/infoframe/generic packet scheduling, DB control, TMDS control characters/patterns/DC balancer, lane enable, and force-disable.
  - `DP1_DP_*`: a second DP instance mirroring the `DP0` register families, showing per-link replication of the same hardware programming model.
- Dependencies visible in the chunk:
  - These macros depend on companion register-address headers and the driver’s register read/modify/write helpers; by themselves they only define field positions.
  - Address-block comments like `dce_dc_dio_dig1_vpg_vpg_dispdec` indicate integration with specific IP sub-blocks and instance numbering.
  - The repeated naming across `DP0`/`DP1`, `VPG1`/`VPG2`, and `DIG1` suggests higher-level code selects an instance base and then applies the corresponding mask family.
- Integration role:
  - This header is central to stream encoder, audio, packetizer, metadata, and link-training code paths.
  - It enables uniform driver logic across multiple outputs by exposing identical field layouts under per-instance prefixes.
  - The many `*_PENDING`, `*_TAKEN`, `*_ACK`, and `*_DISABLE` fields show hardware handshakes around double-buffered updates and packet scheduling.
- Risks:
  - Very high copy/paste risk: the file is dense and repetitive, so confusing `DP0` with `DP1` or `GSP8` with `GSP11` is easy.
  - Field packing requires strict mask/shift usage; raw writes can clobber neighboring bits.
  - `0x...L` masks near the sign bit require attention to C integer types during bit operations.
  - This chunk starts and ends mid-stream, so it is not a complete view of the file; any conclusions should stay local to the visible macros.
- Study notes:
  - Read it by `addressBlock` first; that is the clearest hardware/module boundary.
  - For each register family, pair `__SHIFT` with `__MASK` and infer field width from the mask.
  - Compare `DP0_DP_SEC_*` and `DP1_DP_SEC_*` side by side to understand the template reused across link instances.
  - Status naming is meaningful: `SEND`, `SEND_PENDING`, `SEND_ACTIVE`, `DEADLINE_MISSED`, `EN_DB_PENDING`, and `DB_TAKEN` reveal the expected update lifecycle.
