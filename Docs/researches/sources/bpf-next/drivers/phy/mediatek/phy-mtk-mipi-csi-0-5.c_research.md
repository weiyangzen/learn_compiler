# Research: sources/bpf-next/drivers/phy/mediatek/phy-mtk-mipi-csi-0-5.c

Source group: `group-002977-01ca585269d8`
Grouped report: `Docs/researches/groups/group-002977-01ca585269d8_research.md`

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-mipi-csi-0-5.c`
- Purpose: MediaTek CSI RX PHY driver for MT8365, supporting D-PHY and CD-PHY-capable hardware but only D-PHY operating mode in this implementation.
- Important symbols: `mtk_mipi_cdphy_port` stores PHY type/mode/num_lanes; `mtk_mipi_phy_power_on()` hardcodes a 4-data-plus-1-clock mapping across CSIXA/CSIXB, sets byte-clock inversion, runs type-specific analog EQ tuning, and powers bandgap; `mtk_mipi_cdphy_xlate()` enforces phandle args for CDPHY blocks.
- Dependencies/integration: generic PHY provider, `num-lanes` DT property, optional `phy-type` property, helper macros from `phy-mtk-io.h` and RX register header.
- Risks: only 4D1C D-PHY mode is truly implemented, even for CDPHY-capable instances; non-4-lane DPHY configurations are not explicitly rejected but the power-on mapping remains fixed; `mode` is stored but not used after translation.
- Study notes: EQ tuning is duplicated for both A and B halves because the IP is split into two mirrored register windows.
