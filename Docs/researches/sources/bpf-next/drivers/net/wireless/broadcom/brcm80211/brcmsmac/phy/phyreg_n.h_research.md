# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phyreg_n.h

Source group: `group-002791-6290cff473b0`
Grouped report: `Docs/researches/groups/group-002791-6290cff473b0_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phyreg_n.h`
- Purpose: N-PHY register/table ID and bitfield definitions for MIMO PHY control code.
- Important symbols/configuration: table IDs (`NPHY_TBL_ID_*`), RF-sequencer trigger/status bits (`NPHY_RfseqTrigger_*`, `NPHY_RfseqStatus_*`), RF-sequencer command enums for generic and rev3 hardware (`NPHY_RFSEQ_CMD_*`, `NPHY_REV3_RFSEQ_CMD_*`), classifier/IQ-flip/sample bits, power-control init constants, RSSI source selectors, rev7 gain-code masks, and helper macros `NPHY_IqestIqAccLo/Hi`, `NPHY_IqestipwrAccLo/Hi`, `NPHY_IqestqpwrAccLo/Hi`.
- Dependencies: none visible beyond macro expansion.
- Integration role: this header supplies the symbolic IDs used when loading PHY tables and manipulating N-PHY control registers across revisions.
- Risks: many constants are revision-specific and numerically dense; using a rev3 command on later hardware, or the wrong table ID, would be easy to do and hard to detect from the type system.
- Study notes: separate the file mentally into three groups: table IDs, RF-sequence control, and revision-specific masks/helpers.
