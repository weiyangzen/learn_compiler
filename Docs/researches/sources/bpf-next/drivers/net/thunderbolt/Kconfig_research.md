# Research: sources/bpf-next/drivers/net/thunderbolt/Kconfig

Source group: `group-002705-efee8c7a819d`
Grouped report: `Docs/researches/groups/group-002705-efee8c7a819d_research.md`

## `sources/bpf-next/drivers/net/thunderbolt/Kconfig`
Purpose: Kconfig entry for Thunderbolt/USB4 networking.

- Important symbols/config: `USB4_NET` tristate, depends on `USB4 && INET`.
- Integration role: enables module `thunderbolt_net` implementing Apple ThunderboltIP/USB4NET interoperability.
- Risks: dependency on `INET` indicates visible implementation targets standard IP networking only.
- Study notes: help text explicitly claims interoperability with Windows/macOS implementations of the same protocol.
