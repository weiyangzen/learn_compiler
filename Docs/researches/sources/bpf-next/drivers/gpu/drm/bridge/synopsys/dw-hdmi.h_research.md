# Research: sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-hdmi.h

Source group: `group-001620-73ff815a968c`
Grouped report: `Docs/researches/groups/group-001620-73ff815a968c_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-hdmi.h`
Purpose: register map and bitfield catalog for the Synopsys DW HDMI controller and its integrated PHY/audio/I2C blocks.

- Important symbols: register offsets are grouped by functional block (`IH_*`, `TX_*`, `VP_*`, `FC_*`, `PHY_*`, `AUD_*`, `MC_*`, `CSC_*`, `I2CM_*`). The anonymous `enum` defines many bit encodings consumed by `dw-hdmi.c`.
- PHY support: includes internal PHY I2C register addresses and the HDMI 3D TX PHY register space/constants used by `hdmi_phy_configure_dwc_hdmi_3d_tx()`.
- Configuration relevance: `HDMI_CONFIG0_*`, `HDMI_CONFIG3_*`, `HDMI_PRODUCT_ID*`, and `HDMI_DESIGN/REVISION_ID` are the hardware capability probes that drive runtime feature selection.
- Dependencies: this header is tightly coupled to `dw-hdmi.c`; many macros encode register layouts rather than standalone abstractions.
- Integration role: ABI-like hardware definition layer. Any port, PHY tweak, or debug work in the driver routes through these offsets/masks.
- Risks: the file mixes register addresses, masks, values, and hardware comments in one namespace; misuse is easy because many fields are raw literals. Typos here would silently corrupt unrelated hardware programming.
- Study notes: read it block-by-block alongside the write sequences in `dw-hdmi.c`; the most important groups are `FC_INVIDCONF`, `VP_CONF`, `CSC_*`, `PHY_CONF0`, `AUD_CTS/N`, and interrupt masks/status.
