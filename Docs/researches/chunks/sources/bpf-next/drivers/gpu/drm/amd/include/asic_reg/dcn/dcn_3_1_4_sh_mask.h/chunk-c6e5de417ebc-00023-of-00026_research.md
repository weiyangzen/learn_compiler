## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`

This chunk is a generated-style AMD DCN 3.1.4 register shift/mask header. It defines C preprocessor constants for bitfield positions (`__SHIFT`) and bit masks (`_MASK`) used when programming display hardware registers through MMIO. No functions, structs, includes, or executable logic are visible here; its role is symbolic hardware register metadata.

Important visible register blocks include:

- `DP_DPHY_SYM321_*`: DisplayPort PHY symbol CRC configuration/status/count fields.
- `DP_STREAM_ENC2_*` and `DP_STREAM_ENC3_*`: HPO DP stream encoder clock gating, input mux, audio mux, FIFO control/status, and spare fields.
- `APG2_*` and `APG3_*`: Audio Packet Generator reset/enable, debug generator, packet source selection, audio CRC, status, memory power, and spare fields.
- `DME7_*` and `DME8_*`: Metadata engine controls, double-buffer status/clear bits, missed-transmission flags, and memory power fields.
- `VPG7_*` and `VPG8_*`: Video packet generator generic packet data access, frame/immediate update controls for generic packets 0-14, conflict/lock status, ISRC/MPEG info packet fields, and memory power.
- `DP_SYM32_ENC2_*` and `DP_SYM32_ENC3_*`: Symbol encoder enable/reset, video FIFO, MSA registers, pixel format, SDP/GSP controls 0-14, audio SDP controls, metadata packet controls, VBID/panel replay/video CRC, memory power, and spare fields.
- `MPCC0_*` through `MPCC3_*`: Multi-plane compositor component selection, blending configuration, stereo mode, update-lock selection/status, gains, background color, memory power, and idle/busy/disabled status.
- `MPCC_OGAM0_*`: Output gamma control and LUT programming fields, including RAM A/B region start/end/slope/base/offset and region tables. The chunk ends mid-definition in this block.

Dependencies are implicit: these constants are meant to be paired with register address definitions and AMD display register access helpers elsewhere. Callers likely combine masks and shifts to set fields without hard-coding bit positions. The file is hardware-interface source: changing values affects the driver’s binary behavior against the GPU register ABI.

Risks and sharp edges:

- The chunk begins and ends mid-file; the first visible line appears truncated and the final `MPCC` definition is incomplete.
- Instance-numbered blocks are highly repetitive; copying the wrong instance prefix such as `ENC2` vs `ENC3`, `VPG7` vs `VPG8`, or `DME7` vs `DME8` would silently target the wrong symbolic register set.
- Status/clear fields such as `*_CLR`, `*_DONE_CLEAR`, and overflow clear bits need careful write semantics in callers.
- Masks with full-width values like `0xFFFFFFFFL` and high-bit masks like `0x80000000L` should be handled with appropriate unsigned register types to avoid signedness surprises.
- These definitions should normally be regenerated from authoritative hardware register specs, not manually edited.

Study notes: read this header as a map of hardware bit layouts, not as logic. The pattern is `BLOCK_REGISTER__FIELD__SHIFT` plus `BLOCK_REGISTER__FIELD_MASK`; register programming code will shift values into place and mask them before MMIO writes.
