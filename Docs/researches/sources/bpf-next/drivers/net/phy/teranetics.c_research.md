# Research: sources/bpf-next/drivers/net/phy/teranetics.c

Source group: `group-002702-ad9400fa6121`
Grouped report: `Docs/researches/groups/group-002702-ad9400fa6121_research.md`

## `sources/bpf-next/drivers/net/phy/teranetics.c`
Purpose: driver for Teranetics TN2020 10G PHY with copper/fiber mode distinction.
Important symbols/config: `teranetics_aneg_done()` checks vendor MMD reg 93 to decide whether to trust copper autoneg status; `teranetics_read_status()` hardcodes 10G/full and, for copper-like mode, validates PHYXS lane sync/alignment and AN link status.
Dependencies/integration: Clause 45 phylib path, `gen10g_config_aneg`, custom `match_phy_device()` against C45 device ID lane 3.
Risks/study notes: status model is minimal and assumes full-duplex 10G always; vendor register 93 is magic and undocumented here; fiber mode effectively reports AN done unconditionally.
