# Research: sources/bpf-next/include/dt-bindings/phy/phy-cadence.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/phy/phy-cadence.h`
Purpose: common Cadence SERDES DT constants covering SSC mode and per-family refclk/PLL selectors. Important symbols: `CDNS_SERDES_*SSC`, Torrent selectors `CDNS_TORRENT_*`, and Sierra selectors `CDNS_SIERRA_*`. Dependencies/integration: shared by Cadence PHY drivers and DTs for multiple IP families. Risks/study notes: the namespaces are family-specific; a value valid for Torrent is not meaningful for Sierra.
