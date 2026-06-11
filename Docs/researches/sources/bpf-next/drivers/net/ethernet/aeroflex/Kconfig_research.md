# Research: sources/bpf-next/drivers/net/ethernet/aeroflex/Kconfig

Source group: `group-002381-fa7a03f14b22`
Grouped report: `Docs/researches/groups/group-002381-fa7a03f14b22_research.md`

## `sources/bpf-next/drivers/net/ethernet/aeroflex/Kconfig`
- Purpose: Kconfig entry for the Aeroflex Gaisler GRETH Ethernet MAC driver.
- Important symbols/config: `GRETH` is a `tristate`, depends on `SPARC`, and selects `PHYLIB` plus `CRC32`.
- Dependencies/integration: the SPARC dependency matches the implementation’s use of Open Firmware/platform probing and SPARC-specific helpers.
- Risks/study notes: this is platform-restricted build plumbing; enabling it pulls in PHY support even for the non-gigabit path.
