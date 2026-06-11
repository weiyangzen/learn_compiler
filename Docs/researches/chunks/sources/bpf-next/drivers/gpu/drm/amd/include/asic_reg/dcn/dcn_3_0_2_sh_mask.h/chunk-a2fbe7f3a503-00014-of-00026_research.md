## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`

Partial, generated-style register bitfield header for DCN 3.0.2 display hardware. This chunk is entirely `#define` data: `__SHIFT` and `__MASK` constants that describe register layouts for several MMIO blocks, forming the hardware contract used by driver code that packs/unpacks register fields.

Purpose and visible scope:
- `DP_AUX1` through `DP_AUX4` blocks define AUX channel control/status fields for DisplayPort AUX engines: control, SW/LS transactions, arbitration, interrupts, DPHY TX/RX tuning, GTC sync, and PHY wake.
- `VPG0` defines video packet generator fields for generic packets, MPEG/ISRC payload bytes, frame/immediate update control, lock/conflict status, and memory power state.
- `AFMT0` defines audio formatter fields for HDMI/DP audio packets, IEC 60958 channel status words, audio infoframes, CRC/test/ramp controls, source select, and power state.
- `DME0` defines display metadata engine enable/double-buffer/power controls.
- `DIG0` defines digital frontend/backend, HDMI packetization/infoframes/ACR, TMDS test and balancer controls, metadata packets, FIFO status, lane enable, and audio clock gating.
- `DP0` begins the main DisplayPort stream/link block: link status, pixel format, MSA/VBID, stream enable, video timing `M/N`, framing, DPHY training/scrambling/CRC/PRBS/FEC/fast-training, and interrupt/status bits.

Important symbols/configuration patterns:
- Naming is systematic: `<BLOCK>__<FIELD>__SHIFT` gives bit position; `<BLOCK>__<FIELD>_MASK` gives field mask.
- Repeated AUX instances (`DP_AUX2/3/4`) appear layout-identical aside from prefix, suggesting template-generated per-instance replication.
- Several fields are control/ack/status triplets, especially interrupt and double-buffer paths, e.g. `*_INT`, `*_ACK`, `*_MASK`.
- Some aliases intentionally share the same bit, e.g. `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ`; software must interpret same bit differently by context.
- Packet engines expose many “immediate send/update pending” bits (`VPG_GENERIC*`, `HDMI_GENERIC*`), showing explicit hardware staging and double-buffer semantics.

Dependencies and integration role:
- No code-level dependencies are visible in the chunk beyond the C preprocessor.
- In practice, this header is a lookup table for other driver code in the AMD display pipeline: register accessor code combines raw register values with these masks/shifts to program DP AUX, HDMI/TMDS, audio, metadata, and packet generation blocks.
- The `addressBlock:` comments are useful study anchors: they partition the file by hardware IP block rather than by software module.

Risks:
- This file is highly duplication-heavy; prefix mixups (`AUX2` vs `AUX3`, `DIG0` vs `DP0`) are an obvious maintenance hazard.
- `_SHIFT`/`_MASK` misuse would silently program wrong bits; there is no type safety here.
- Status/ack/pending bits imply write ordering matters, especially for double-buffered packet engines and interrupt clears.
- Shared-bit aliasing can mislead refactors or automated tooling.
- This is only a partial view: the chunk starts mid-definition and ends mid-`DP0_DP_SEC_CNTL`, so surrounding register context is missing.

Study notes:
- Read this as hardware taxonomy, not business logic.
- Group by block when learning it: AUX transport, packet generation (`VPG0`), audio formatting (`AFMT0`), metadata (`DME0`), digital encoder/HDMI/TMDS (`DIG0`), then main DP link engine (`DP0`).
- For reverse navigation, search by block prefix first; the prefix usually maps directly to one hardware instance.
- Repeated AUX/VPG/HDMI patterns suggest other nearby files or chunks likely carry sister instances with the same field model.
