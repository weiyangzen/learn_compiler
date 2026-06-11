# Research: sources/bpf-next/drivers/net/wireless/silabs/wfx/Kconfig

Source group: `group-002911-c85f525e97d8`
Grouped report: `Docs/researches/groups/group-002911-c85f525e97d8_research.md`

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/Kconfig`
- Purpose: config entry for the `wfx` driver.
- Important symbols/config: `config WFX` is tristate, depends on `MAC80211`, requires `SPI || MMC`, and blocks `WFX=y` with `MMC=m` via `depends on MMC || !MMC`.
- Integration/risk/study notes: the help text captures a key integration constraint: SDIO vendor IDs are unreliable, so DT declaration is required to avoid probe conflicts. Study this before looking at probe logic in `bus_sdio.c`.
