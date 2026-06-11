# Research: sources/bpf-next/drivers/net/ethernet/sfc/falcon/tenxpress.c

Source group: `group-002641-bc146a1b4646`
Grouped report: `Docs/researches/groups/group-002641-bc146a1b4646_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/tenxpress.c`
PHY driver for the SFX7101 10GBASE-T device, centered on MDIO register programming, low-power/loopback reconfiguration, autonegotiation, LED control, and offline BIST-style testing. Key symbols are `TENXPRESS_REQUIRED_DEVS`, `SFX7101_LOOPBACKS`, `struct tenxpress_phy_data`, `tenxpress_special_reset`, `sfx7101_check_bad_lp`, and the exported `falcon_sfx7101_phy_ops`. It depends on Clause 45 MDIO helpers, board-specific `init_phy`, XAUI reset, and the common PHY/link configuration helpers. Risks include reset side effects on MAC stats/XGXS, heuristic “bad link partner” detection after repeated failures, and the fact that loopback/phy-mode transitions can force disruptive resets.
