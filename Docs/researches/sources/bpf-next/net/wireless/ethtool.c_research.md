# Research: sources/bpf-next/net/wireless/ethtool.c

Source group: `group-004154-685cc84cfc00`
Grouped report: `Docs/researches/groups/group-004154-685cc84cfc00_research.md`

## `sources/bpf-next/net/wireless/ethtool.c`
- Purpose: fills `ethtool_drvinfo` for wireless netdevices.
- Important symbols: `cfg80211_get_drvinfo()` populates `driver`, `version`, `fw_version`, and `bus_info`.
- Dependencies: `wireless_dev`, `wiphy_dev()`, platform driver name, kernel release via `init_utsname()`.
- Integration role: shared helper for drivers that delegate ethtool identification fields to cfg80211.
- Risks: values are informational only; missing driver/firmware strings degrade to `"N/A"`.
- Study notes: extremely small file, mainly a convenience wrapper around existing device metadata.
