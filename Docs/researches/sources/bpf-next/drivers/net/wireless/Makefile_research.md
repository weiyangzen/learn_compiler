# Research: sources/bpf-next/drivers/net/wireless/Makefile

Source group: `group-002719-dca3eda97bbb`
Grouped report: `Docs/researches/groups/group-002719-dca3eda97bbb_research.md`

## `sources/bpf-next/drivers/net/wireless/Makefile`
Purpose: top-level wireless driver build dispatch by vendor config symbols. Important config: `obj-$(CONFIG_WLAN_VENDOR_*) += ...`, plus `virtual/` under `CONFIG_WLAN`.
Dependencies/integration: ties Kconfig selections to subdirectory compilation. Study notes: `admtek/` is only built when `CONFIG_WLAN_VENDOR_ADMTEK` is enabled.
