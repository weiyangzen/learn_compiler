# Research: sources/bpf-next/drivers/interconnect/mediatek/Kconfig

Source group: `group-002038-f52b20601ca5`
Grouped report: `Docs/researches/groups/group-002038-f52b20601ca5_research.md`

## `sources/bpf-next/drivers/interconnect/mediatek/Kconfig`
- Purpose: Kconfig menu for MediaTek EMI interconnect drivers.
- Important symbols/configuration: umbrella bool `INTERCONNECT_MTK`; shared `INTERCONNECT_MTK_DVFSRC_EMI` depends on `MTK_DVFSRC`; platform tristates for `MT8183`, `MT8195`, `MT8196` depend on the shared EMI symbol.
- Dependencies/integration: reflects that these drivers talk to the MediaTek DVFSRC MCU rather than standalone NoC hardware programming.
- Risks/study notes: base symbol is `bool`, so SoC drivers cannot be modules unless the umbrella is built in; that may be deliberate but is worth noticing.
