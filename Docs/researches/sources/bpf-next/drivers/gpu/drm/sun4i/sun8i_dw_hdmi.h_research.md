# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_dw_hdmi.h

Source group: `group-001807-f5c6b01db87b`
Grouped report: `Docs/researches/groups/group-001807-f5c6b01db87b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_dw_hdmi.h`
Purpose: shared register definitions and data structures for the DW-HDMI wrapper and the Allwinner HDMI PHY driver/clock helper. Important structures are `sun8i_hdmi_phy_variant`, `sun8i_hdmi_phy`, `sun8i_dw_hdmi_quirks`, and `sun8i_dw_hdmi`.
Integration/study notes: this header is the ABI boundary between wrapper, PHY, and PHY-clock code; the large register macro set documents that newer HDMI support is split between Synopsys IP and a substantial vendor PHY block.
