# Research: sources/bpf-next/drivers/net/wireless/st/cw1200/Kconfig

Source group: `group-002912-9586cfbea51f`
Grouped report: `Docs/researches/groups/group-002912-9586cfbea51f_research.md`

## `sources/bpf-next/drivers/net/wireless/st/cw1200/Kconfig`
- Defines the core `CW1200` tristate driver and its two transport variants, `CW1200_WLAN_SDIO` and `CW1200_WLAN_SPI`.
- Core depends on `MAC80211 && CFG80211`; bus variants add `MMC` or `SPI`.
- Help text documents an important architectural fact: the core is transport-agnostic, and platform-specific reset/clock/power data is expected from board code.
- Integration role: chooses whether only the common core or also SDIO/SPI frontends are built.
- Study note: the SDIO help explicitly calls out `cw1200_sdio_set_platform_data()` as the override path for non-default boards.
