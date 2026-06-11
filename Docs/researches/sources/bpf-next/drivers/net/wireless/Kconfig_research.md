# Research: sources/bpf-next/drivers/net/wireless/Kconfig

Source group: `group-002719-dca3eda97bbb`
Grouped report: `Docs/researches/groups/group-002719-dca3eda97bbb_research.md`

## `sources/bpf-next/drivers/net/wireless/Kconfig`
Purpose: top-level wireless LAN menu and subdirectory inclusion list. Important config: `menuconfig WLAN`, depends on `NET` and `!S390`, selects `WIRELESS`, sources vendor Kconfigs and `virtual/`.
Dependencies/integration: build-time entry point for wireless driver families including `admtek`. Risks/study notes: this file only gates visibility/selection; it does not itself enable specific hardware drivers.
