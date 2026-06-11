## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`

Partial generated-style register offset header for AMD DCN 4.1 display hardware. This chunk maps symbolic register names to numeric offsets plus companion `*_BASE_IDX` selectors used by register access code to choose the correct MMIO/register base.

Important visible register groups include HPO HDMI blocks (`HDMI_LINK_ENC`, `HDMI_FRL_ENC`, `HDMI_STREAM_ENC`, `HDMI_TB_ENC`), HDMI audio/infoframe helpers (`AFMT4`, `VPG4`, `DME4`), DisplayPort stream/link/PHY blocks for instances 0-3 (`DP_STREAM_ENC*`, `APG*`, `DME5-8`, `VPG5-8`, `DP_SYM32_ENC*`, `DP_LINK_ENC*`, `DP_DPHY_SYM32*`), low-power/display control (`DLPC_*`), DP CSS/PHY transmitter blocks (`DPCSSYS_CR*`, `RDPCSTX*`), HDA/Azalia controller and stream descriptors, and several indirect debug-index macros prefixed with `ix`.

Dependencies are implicit: this file is not standalone logic, but a hardware ABI map consumed by AMD DRM/DCN code and likely paired with mask/shift headers and register access macros elsewhere. The visible pattern is `regNAME` for register offsets and `regNAME_BASE_IDX` for address-space selection. `ix...` symbols appear to be indirect debug register indices rather than normal MMIO offsets.

Integration role is low-level and brittle: display/audio/link encoder code can refer to stable symbolic names instead of hard-coded numbers. Repeated instance blocks show predictable per-instance layouts, especially DP stream encoder, APG, VPG, DME, SYM32 encoder, DPHY, RDPCSTX, and Azalia stream descriptors. Some different symbols intentionally share the same numeric offset, representing aliased or packed registers such as HDA CORB/RIRB fields and stream descriptor `FIFO_SIZE`/`FORMAT`.

Risks: any incorrect numeric value or `BASE_IDX` can silently target the wrong hardware register. Duplicate offsets are normal here, so deduplication or “cleanup” would be unsafe without hardware docs. The chunk starts and ends mid-file, with the final visible line truncated at `#define ixMPCC_MCM3_ID10`, so syntax and include guards cannot be assessed from this view. Manual edits should be avoided unless regenerated or checked against the authoritative register database.

Study notes: read this as data, not behavior. The address-block comments are the best map for grouping symbols by hardware unit. For debugging register access, verify both the symbolic register and its `*_BASE_IDX`; matching the offset alone is not enough.
