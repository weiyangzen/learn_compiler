# Research: sources/bpf-next/drivers/phy/ti/phy-gmii-sel.c

Source group: `group-002991-4bd893d41e1e`
Grouped report: `Docs/researches/groups/group-002991-4bd893d41e1e_research.md`

## `sources/bpf-next/drivers/phy/ti/phy-gmii-sel.c`
- Purpose: TI CPSW PHY-interface mode selector; it does not drive an external PHY, but programs SoC control/syscon bits so each Ethernet port runs MII/RMII/RGMII/SGMII/QSGMII/USXGMII as supported.
- Key symbols: `phy_gmii_sel_mode()`, per-SoC `phy_gmii_sel_soc_data`, per-port regfield tables, `phy_gmii_sel_of_xlate()`, and resume-time restoration in `phy_gmii_sel_resume_noirq()`.
- Dependencies/integration/risk: integrates through regmap/regmap-field, DT match data, `ti,qsgmii-main-ports`, and PHY provider translation arguments; some SoCs derive port count and base offset from OF address data. Risks include mode support varying sharply by compatible, fixed-TX-delay SoCs rejecting RGMII ID modes, and resume restore relying only on cached `phy_if_mode` rather than a fuller hardware state snapshot.
