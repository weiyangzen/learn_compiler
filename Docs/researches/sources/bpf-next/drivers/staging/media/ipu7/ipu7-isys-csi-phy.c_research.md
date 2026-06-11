# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-csi-phy.c

Source group: `group-003337-3e1148639615`
Grouped report: `Docs/researches/groups/group-003337-3e1148639615_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-csi-phy.c`
- Purpose: CSI-2/CDPHY/DPHY bring-up and tuning for ISYS ports, including controller setup, data-ID monitor programming, PHY programming tables, and power up/down.
- Important symbols: register access wrappers (`dwc_phy_*`, `dwc_csi_*`, `gpreg_write`), controller init `ipu7_isys_csi_ctrl_cfg()`, data-ID configuration, `ipu7_isys_dphy_config()`, `ipu7_isys_cphy_config()`, `ipu7_isys_csi_phy_powerup()/powerdown()`.
- Dependencies: ISYS/bus/buttress/platform/CSI register headers, V4L2 media graph APIs, MIPI CSI-2 helpers.
- Integration role: programs the physical receiver and CSI host according to lane count, PHY mode, aggregation mode, and sensor-provided frame descriptors.
- Risks: very table- and magic-number-heavy; global `data_ids` bitmap is static shared state in this translation unit with no visible release path here; `ipu7_isys_csi_ctrl_dids_config()` return value is ignored in `powerup()`, so monitor-programming failure does not visibly abort PHY bring-up.
- Study notes: Port A/B aggregation is special-cased for non-IPU7 hardware; study powerup in order: reset, GPREG lane mode, controller config, DID config, PHY tuning, release reset, wait ready.
