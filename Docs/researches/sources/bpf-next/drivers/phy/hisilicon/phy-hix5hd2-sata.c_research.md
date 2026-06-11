# Research: sources/bpf-next/drivers/phy/hisilicon/phy-hix5hd2-sata.c

Source group: `group-002976-125cfcf1bc43`
Grouped report: `Docs/researches/groups/group-002976-125cfcf1bc43_research.md`

## `sources/bpf-next/drivers/phy/hisilicon/phy-hix5hd2-sata.c`
- Purpose: SATA PHY init routine for HiSilicon HIX5HD2. It optionally powers the PHY through a syscon bit, resets the PHY, and loads static amplitude/pre-emphasis/speed-mode settings.
- Important symbols/configuration: `struct hix5hd2_priv`, `hix5hd2_sata_phy_init()`, `hisilicon,power-reg` DT property, hard-coded `MPLL_MULTIPLIER_*`, amplitude, and pre-emphasis constants.
- Dependencies/integration: Mostly direct MMIO; optional peripheral syscon is only used for a platform-specific power-enable bit. Exposed as a simple generic PHY.
- Risks/study notes: The driver performs only init, not exit/power-off. Speed-mode sequencing toggles through GEN1/GEN3/GEN2 states with sleeps; this looks vendor-prescribed and is worth preserving exactly.
