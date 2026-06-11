# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-csi-phy.h

Source group: `group-003337-3e1148639615`
Grouped report: `Docs/researches/groups/group-003337-3e1148639615_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-csi-phy.h`
- Purpose: public interface for CSI PHY bring-up/teardown and PHY mode constants.
- Important symbols: `PHY_MODE_DPHY`, `PHY_MODE_CPHY`, `ipu7_isys_csi_phy_powerup()`, `ipu7_isys_csi_phy_powerdown()`.
- Integration role: minimal API boundary between stream/control code and the PHY programming unit.
- Risks: none in the header itself; mode values must stay aligned with users in `ipu7-isys-csi-phy.c`.
- Study notes: this header is intentionally small because nearly all complexity lives in the implementation tables and MMIO helpers.
