## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`

This chunk is part of an auto-generated register bitfield header for AMD DCN 1.0 display hardware. It defines `__SHIFT` and `__MASK` macros for DIG/DP engine instances 5 and 6, covering HDMI/TMDS/audio formatter (`AFMT`) and DisplayPort (`DP`) control/status registers. There is no executable logic here; the file is a hardware interface description used by driver code to pack/unpack MMIO register fields.

Important symbol groups visible here:
- `DIG5_AFMT_*` / `DIG6_AFMT_*`: audio and infoframe packet formatting fields, including ISRC payload bytes, MPEG/audio infoframes, IEC60958 channel status, CRC/test ramp controls, audio source selection, and generic packet update state.
- `DIG5_HDMI_*` / `DIG6_HDMI_*`: HDMI packet scheduling and status fields such as generic packet send/continue bits, audio/ACR/VBI/infoframe control, deep color, scrambling, AVMUTE/general control, and double-buffer ownership (`*_DB_CONTROL`).
- `DIG5_TMDS_*` / `DIG6_TMDS_*`: TMDS lane/control character generation, sync/control bit patterns, data balancer, per-control-line generation controls, and lane enable/configuration.
- `DIG5_DIG_*` / `DIG6_DIG_*`: front-end/back-end digital block selects, enable bits, FIFO/CRC/test pattern controls, lane enables, and output mode selection.
- `DP5_DP_*` / `DP6_DP_*`: DisplayPort link/video timing/framing, DPHY training/scrambling/PRBS/CRC, MSA timing and misc fields, secondary-data packet scheduling (`SEC_*`), MSE slot allocation/rate control, MSO/DSC enablement, and readback/status registers.

Configuration patterns are very regular:
- Nearly every field is expressed as a `FOO__BAR__SHIFT` plus `FOO__BAR_MASK` pair.
- Multi-byte payload registers are split into packed 8-bit lanes, e.g. `AFMT_GENERIC_0..7`, `AFMT_ISRC1_*`, `AFMT_ISRC2_*`.
- Per-instance duplication is explicit: DIG5/DP5 and DIG6/DP6 repeat the same layout with different prefixes instead of using parameterized macros.
- The chunk is organized by address blocks, e.g. `dce_dc_dio_dp5_dispdec`, `dce_dc_dio_dig6_dispdec`, `dce_dc_dio_dp6_dispdec`.

Dependencies and integration role:
- These macros depend on consumers having matching register address definitions and bitfield composition helpers; this chunk only provides field positions/masks.
- They are integration-critical for the AMD DRM display stack because they encode the exact hardware programming contract for HDMI/DP transport, audio packets, training patterns, MSA timing, and sideband packet scheduling.
- They are ABI/binary-tooling relevant in the sense that any generated register writes/readbacks must match these masks exactly; mistakes become hardware-visible immediately.

Risks:
- High copy/paste risk across mirrored DIG5/DIG6 and DP5/DP6 blocks; a single bad mask or shift would silently program the wrong field.
- No type safety or range checking: callers must shift/mask correctly and avoid overflow or stale bits.
- Field names are authoritative but terse; misunderstanding protocol semantics like `GSPx_SEND`, `VBID`, `MSE`, `MSO`, `DSC`, or `60958` can cause subtle link/audio issues.
- This chunk ends mid-definition (`DP6_DP_SEC_CNTL2...`), so the DP6 secondary-packet control block is only partially visible here.

Study notes:
- Read this as a hardware schema, not normal C code.
- Start from repeated families: AFMT audio/infoframes, HDMI packet control, TMDS output shaping, then DP link/DPHY/SEC/MSE blocks.
- When tracing driver behavior, map a runtime register write to its corresponding `__SHIFT`/`MASK` pair and verify the engine instance prefix (`DIG5` vs `DIG6`, `DP5` vs `DP6`).
- The most operationally important areas in this chunk are DP link training/CRC/timing fields and AFMT/HDMI audio packet fields, since those are common failure points for display bring-up and audio transport.
