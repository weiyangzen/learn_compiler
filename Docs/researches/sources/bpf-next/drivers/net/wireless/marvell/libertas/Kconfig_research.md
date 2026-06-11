# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas/Kconfig

Source group: `group-002824-759851a63809`
Grouped report: `Docs/researches/groups/group-002824-759851a63809_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/Kconfig`
- Purpose: Kconfig entries for the Libertas core and bus frontends.
- Important configuration: `LIBERTAS` core depends on `USB || MMC || SPI` and `CFG80211`, selects `FW_LOADER`; bus modules `LIBERTAS_USB`, `LIBERTAS_SDIO`, `LIBERTAS_SPI`; optional `LIBERTAS_DEBUG`, `LIBERTAS_MESH`.
- Integration role: separates common library from transport drivers and optional mesh/debug features.
- Risks: enabling `LIBERTAS_DEBUG` changes compile-time behavior via debug macros; mesh support adds extra objects and interface modes.
